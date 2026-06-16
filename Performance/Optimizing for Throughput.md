
# Throughput & Thread Pooling

#multithreading #java #performance #throughput #thread-pool

> **Goal:** Understand the throughput metric and how to improve it using multithreading and thread pooling.

---

## What is Throughput?

- Number of tasks completed in a given period of time
- Measured in **tasks / second**
- Relevant when: you have a **continuous stream of tasks** and want to process as many as possible, as fast as possible

> See also: [[Performance Optimization#^2af198]]

---

## Approach 1 — Break Each Task into Sub-tasks

- Same idea as reducing latency 
- If each task takes time `T`, and broken into `N` sub-tasks running in parallel → each sub-task takes `T/N`
- Theoretical max throughput: **N/T** (N times better than sequential)

**Problem:** Same overhead costs as before:

- Preprocessing to split the task
- Postprocessing to combine results
- Waiting for the slowest sub-task

> ❌ Unnecessary overhead for throughput — better approach exists

---

## Approach 2 — One Task Per Thread (Preferred)

- Run each **independent task on its own thread** — no splitting needed
- Theoretical max throughput: also **N/T**
- But in practice, **much more likely to achieve** this than Approach 1

**Why it's better:**

- Tasks are inherently independent — no preprocessing or splitting needed
- No need to wait for one task to finish before starting another
- No result aggregation needed — each task produces its own result
- Can use advanced techniques (thread pooling, non-blocking queues) to minimize remaining overhead

---

## Thread Pooling

### The Problem with Creating Threads Every Time

- Creating a new thread for every task is expensive
- Thread creation has overhead — repeated for every single task

### What is a Thread Pool?

```
Tasks → [ Queue ] → [ Thread 1 ]
                  → [ Thread 2 ]
                  → [ Thread 3 ]
                  → [ Thread N ]
```

- Threads are **created once** and reused for future tasks
- Tasks are fed into a **queue**
- Each thread picks the next task from the queue when it becomes free
- If all threads are busy → tasks wait in the queue
- Keep threads busy + keep feeding tasks → **maximum throughput**

> Implementing an efficient, low-overhead thread pool and queue is non-trivial — Java provides ready-made implementations

---

## Java — `FixedThreadPool` Executor

```java
// Create a thread pool with N threads (ideally = number of cores)
int numberOfThreads = Runtime.getRuntime().availableProcessors();
ExecutorService threadPool = Executors.newFixedThreadPool(numberOfThreads);

// Submit a task to the queue
threadPool.execute(() -> {
    // task logic here
});

// Shutdown the pool when done
threadPool.shutdown();
```

**Key points:**

- `newFixedThreadPool(n)` — creates exactly `n` threads, reused for all tasks
- Has a **built-in queue** — no manual queue management needed
- Pass any `Runnable` into `.execute()` to enqueue a task
- Threads are **not recreated** between tasks — just reused

---

## Throughput Summary

| Approach             | Max Throughput | Practical Achievement | Overhead                 |
| -------------------- | -------------- | --------------------- | ------------------------ |
| Sequential           | `1/T`          | Achievable            | None                     |
| Break into sub-tasks | `N/T`          | Hard to reach         | Split + aggregate cost   |
| One task per thread  | `N/T`          | Much easier to reach  | Minimal with thread pool |

- Performance improvement factor: **N** (where N = number of threads = number of cores)
- Thread pooling eliminates thread creation cost → near-optimal throughput

---
