# WorkerThreadPool

WorkerThreadPool is a standalone, general-purpose C++20 library concept for running application-defined tasks on a configurable set of worker threads.

> **Status:** Concept stage. This repository contains a description only; the library implementation is not available yet.

## Concept

The pool queues typed task inputs and applies a caller-supplied processing action to each input. A bounded queue accepts work from producers, and a configurable set of worker threads takes queued items and processes them concurrently. The action runs outside the queue lock so producers and other workers can continue using the queue.

Tasks may carry an optional sequence tag. A worker will not start a task while another task with the same tag is being processed, while untagged tasks and tasks with other tags can proceed in parallel. This supports parallel processing while preserving per-sequence serialization.

The pool can be paused and resumed. On stop, callers can choose to cancel queued items or let the queue drain before workers join. Running actions are allowed to finish. Queue size, worker activity, and processing rates can be exposed through monitoring.

## Pool lifecycle

```mermaid
stateDiagram-v2
    [*] --> Running: start workers
    Running --> Paused: pause
    Paused --> Running: resume
    Running --> Draining: stop and drain
    Paused --> Draining: stop and drain
    Running --> Cancelling: stop and cancel queued tasks
    Paused --> Cancelling: stop and cancel queued tasks
    Draining --> Stopped: queue empty and active tasks finished
    Cancelling --> Stopped: active tasks finished
    Stopped --> [*]
```

Pausing prevents workers from starting more tasks; active tasks continue. Draining completes accepted queued tasks before stopping. Cancelling removes tasks that have not started, then waits for active tasks to finish.

## Processing flow

```text
Producer → bounded task queue → eligible task selection → worker action
                  ↑                                      │
                  └──── completion updates monitoring ───┘
```

Optional batching/autoflush can release queued work at a configured batch threshold or timer interval. Thread naming and CPU affinity are optional platform integrations; they are not required by the portable core.

The library is intended for background task processing in any kind of application. It has no dependency on application frameworks, domain-specific components, or external logging and monitoring services.
