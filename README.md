# WorkerThreadPool

WorkerThreadPool is a general-purpose C++20 concurrency library for running application tasks on a fixed set of reusable worker threads. Applications submit work through the pool; the pool manages task scheduling, its bounded queue, and worker lifecycle.

## Capabilities

- Run many submitted tasks using a configured number of persistent worker threads.
- Bound the number of tasks waiting in the queue, independently of the worker count.
- Retrieve each accepted task's value or exception through a future.
- Optionally serialize tasks that share a user-provided key, while allowing unrelated tasks to run concurrently.
- Start workers explicitly after configuring the pool, and pause or resume task execution.
- Drain queued tasks or cancel work that has not started during shutdown.
- Query pool health or receive status notifications as the queue approaches capacity and when pool state changes.

## How it works

```mermaid
flowchart LR
    A[Application submits task] --> B[Bounded task queue]
    B --> C{Eligible task available?}
    C -->|yes| D[Available worker runs task]
    C -->|no| B
    D --> E[Future receives result or exception]
    E --> F[Worker becomes available]
    F --> C
```

Each accepted task receives an internal task ID. A task may also carry an optional serialization key. Tasks with the same key run one at a time in submission order; tasks with different keys, or no key, can run concurrently.

The pool reports queue pressure when it reaches 90% capacity and again when it becomes full. Full queues reject new submissions until space is available. The caller also receives an immediate status for each submission attempt.

The pool manages synchronization for its queue and scheduler. Applications remain responsible for synchronizing shared data accessed outside the pool or by tasks that do not share a serialization key.

For design details and behavior guarantees, see [the design and specification](docs/design-specification.md).
