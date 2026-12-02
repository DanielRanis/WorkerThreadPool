# WorkerThreadPool — Design and Specification

## 1. Purpose

WorkerThreadPool is a standalone, general-purpose C++20 concurrency library. It provides a reusable set of worker threads and a bounded task queue so applications can run independent subtasks concurrently without implementing their own task scheduler, queue synchronization, or worker lifecycle.

The design follows a task-queue worker-pool architecture: applications submit work; the pool selects eligible tasks; persistent worker threads execute them; and each accepted task reports its outcome to its caller.

## 2. Design goals

- Support concurrent submission by multiple application threads.
- Keep worker threads alive and reuse them across tasks.
- Bound pending work independently of the configured worker count.
- Return each accepted task's result or exception to its submitter.
- Serialize tasks that share an optional user-provided key while allowing unrelated tasks to run concurrently.
- Expose pool health through a thread-safe snapshot and event notifications.
- Use standard C++20 techniques, RAII, and a compiled scheduler implementation hidden behind PImpl where practical.
- Keep the core independent of application frameworks, domains, logging systems, and monitoring services.

## 3. Core model

The pool has two independent capacities:

- **Worker count:** the number of persistent threads that can execute tasks concurrently.
- **Queue capacity:** the maximum number of pending tasks waiting to run. Active tasks do not occupy pending queue slots.

Each accepted task receives an internal unique task ID. A task may also carry an optional serialization key of type `std::uint64_t`, represented as `std::optional<std::uint64_t>` in the design. Task IDs identify individual tasks; serialization keys identify groups of tasks that must not overlap. Applications may reuse a key for every task that operates on the same logical resource.

The library may allocate memory for task wrappers, results, and other runtime state. A bounded queue limits the number of pending tasks, but it does not promise a fixed byte limit when task and result sizes vary. Unnecessary allocations should be avoided where practical and performance should be measured before optimizing.

## 4. Task submission and results

Submission is nonblocking with respect to queue capacity. It reports immediately whether the task was accepted. An accepted task provides a `std::future<T>` for a value-returning callable or `std::future<void>` for a callable with no result. Submission rejection has no future because the task was not accepted.

Expected submission outcomes include:

- Accepted.
- Pool not started.
- Queue full.
- Pool stopping or stopped.

Allocation failures or exceptions while constructing a task wrapper may be thrown synchronously by the submission call. In that case the task has not been accepted and is not queued.

When a task is accepted, the pool owns the callable and the values it needs to invoke it, subject to the lifetime semantics documented by the eventual API. The worker catches exceptions thrown by the task, records a task failure, and stores the exception in the task's future. The exception is rethrown on the caller's thread when `future.get()` is called. A worker must not allow a task exception to escape its thread entry point.

`future.get()` waits if the task is still running. Once ready, it returns the value, returns normally for `void`, or rethrows the stored exception. A standard future is single-consumer; shared result access is outside the initial contract.

## 5. Queue capacity and backpressure

The queue has a finite configured capacity. When occupancy crosses 90%, the pool issues a near-capacity status event. When it becomes full, the pool issues a full-queue event and rejects new submissions until a pending slot becomes available. The caller also receives an immediate status for each rejected attempt.

Notifications are transition-based to avoid repeated alerts for the same saturation period. A recovery event is issued when occupancy falls below the 90% threshold. The exact integer rounding at small capacities is an implementation detail to define alongside the public API.

The scheduler should count a task as pending from successful queue acceptance until a worker claims it or it is cancelled. A task waiting for its serialization key still occupies a pending queue slot.

## 6. Serialization keys and scheduling

Serialization keys are optional user-supplied `std::uint64_t` values:

- Tasks with no key are eligible whenever a worker is available.
- Tasks with distinct keys may execute concurrently.
- Tasks with the same key must never overlap and must start in submission order.
- A task blocked by an active task with the same key must not prevent unrelated eligible tasks from running.

The key coordinates only tasks submitted to the same pool. It is not a mutex protecting data from application code or other pools. Applications remain responsible for synchronization when shared data is also accessed outside the pool or through tasks that do not use the same key.

## 7. Lifecycle and worker management

The caller configures the pool, registers its status callback, and explicitly starts the workers. Construction alone does not start threads. Configuration values for worker count and queue capacity must be positive.

The intended lifecycle states are:

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Running: start succeeds
    Running --> Paused: pause
    Paused --> Running: resume
    Running --> Draining: shutdown with drain
    Paused --> Draining: shutdown with drain
    Running --> Cancelling: shutdown with cancel-pending
    Paused --> Cancelling: shutdown with cancel-pending
    Draining --> Stopped: queue empty and active tasks finished
    Cancelling --> Stopped: active tasks finished
    Stopped --> [*]
```

Lifecycle rules:

- `start()` creates exactly the configured number of workers. A second start reports `already_started`.
- The pool is one-shot and cannot be restarted after shutdown.
- If worker creation fails partway through startup, already-created workers are stopped and joined; the pool must not remain partially running. The failure is reported synchronously.
- Submissions before start report `not_started`.
- `pause()` prevents workers from claiming new tasks; tasks already running continue. Submissions remain accepted while paused until queue capacity is reached.
- `resume()` wakes workers so they can claim eligible work.
- Shutdown rejects new submissions.
- A drain shutdown processes all accepted pending tasks, including resuming a paused pool as needed, then joins workers.
- A cancel-pending shutdown cancels queued tasks, lets running tasks finish, then joins workers.
- The destructor uses cancel-pending shutdown and joins workers.
- Calling blocking shutdown from one of the pool's own worker threads returns `called_from_worker_thread` without changing pool state. Shutdown is initiated by an application or coordinator thread.

Worker threads are persistent: after processing a task and publishing its result, a worker becomes available to process another eligible task. The library never forcibly terminates arbitrary user code.

## 8. Cancellation and completion

Cancellation applies only to tasks accepted but not yet claimed by a worker. For every cancelled task, its future becomes ready with a dedicated task-cancelled exception, and the cancelled-task counter is incremented. Running tasks cannot be safely force-stopped and are allowed to finish normally or fail with their own exception.

The same cancellation semantics apply to an explicit pending-task cancellation operation, cancel-pending shutdown, and destructor shutdown.

## 9. Health snapshots and notifications

The pool provides both:

- A thread-safe query that returns a current `PoolStats` snapshot.
- A status callback that receives that same stats structure together with the reason for the notification.

The initial snapshot fields are:

- Lifecycle state.
- Configured, active, and idle worker counts.
- Current queue depth, queue capacity, and high-water mark.
- Counts of accepted, rejected, started, completed, failed, and cancelled tasks.
- Status callback failure count.

For consistent accounting, `completed` counts tasks whose callables return normally; failed tasks are counted separately. Callback notifications are issued for lifecycle changes, queue threshold transitions, and task or worker failures. Successful task completions update the statistics but do not each trigger a callback. Applications can query `PoolStats` at any time for the latest values.

Callback rules:

- The callback is configured before `start()` and remains fixed for the pool's lifetime.
- The pool owns a copy of the callback object. Any referenced external state must outlive the pool.
- Callbacks run outside the scheduler lock on the thread that detects the event. They may therefore be called concurrently from submitter and worker threads and should be quick and thread-safe.
- Exceptions thrown by a callback are caught, counted, and do not escape into worker or submitter code. Callback failures do not recursively trigger the callback.

## 10. C++ interface and implementation direction

The public interface uses a non-template pool type with a PImpl-managed scheduler. A templated C++20 submission facade accepts callables and arguments of different types and determines each result type from the callable. Type erasure bridges these submissions to the common internal task queue. `std::future<T>` communicates per-task completion and exceptions.

Public declarations belong in the namespaced public header. The complete `Impl` type, destructor, and move-operation definitions belong in the `.cpp` after `Impl` is complete. Copying the pool is disabled; moving transfers ownership of its implementation state.

Standard C++20 facilities and conventions should be used where they improve safety and clarity: RAII, `std::invoke`, forwarding references, appropriate constraints, explicit ownership, and no global `using namespace` directives in public headers. The API should remain focused rather than adding abstractions without a concrete use case.

## 11. Scope boundaries

The portable scheduler core covers task submission, queue capacity, worker lifecycle, keyed serialization, task results, and pool health. Batching or timed autoflush, thread naming, and CPU affinity may be optional extensions. The pool is not an I/O reactor, workflow engine, or real-time scheduler. It does not remove the need for application synchronization where tasks share state outside the same serialization key.
