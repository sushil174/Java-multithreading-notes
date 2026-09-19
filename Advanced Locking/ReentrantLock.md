

> [!info] Overview The `ReentrantLock` works like the `synchronized` keyword, but requires **explicit locking and unlocking**, and unlocks more advanced control over locking behavior.

## Related

- [[Critical Section & Synchronization|syncronized keyword]]
- [[Locking strategies and Deadlocks|Deadlocks]]

---

## 1. Synchronized vs. ReentrantLock

![[Pasted image 20260919233326.png]]

|Aspect|`synchronized`|`ReentrantLock`|
|---|---|---|
|Locking|Implicit — happens at block entry|Explicit — call `.lock()`|
|Unlocking|Implicit — happens at block exit|Explicit — call `.unlock()`|
|Object used|Any arbitrary object|`ReentrantLock` (implements `Lock` interface)|

```java
// synchronized
synchronized (lockObject) {
    // critical section
}

// ReentrantLock
Lock lock = new ReentrantLock();
lock.lock();
try {
    // critical section
} finally {
    lock.unlock();
}
```

> [!warning] Risk of explicit unlocking
> 
> - Forgetting to call `unlock()` leaves the lock held **forever** → deadlock.
> - If an exception is thrown inside the critical section, `unlock()` may never be reached.


![[Pasted image 20260919233430.png]]

> [!tip] Safe pattern Always wrap the critical section in `try { ... } finally { lock.unlock(); }`. This guarantees the lock is released **no matter what** happens — even after a `return` statement, which isn't possible with `synchronized`.

---

## 2. Testing / Introspection Methods

Useful for inspecting lock state, especially in tests of multi-threaded code.

- **`getQueuedThreads()`** — list of threads currently waiting to acquire the lock
- **`getOwner()`** — the thread currently holding the lock
- **`isHeldByCurrentThread()`** — `true` if the current thread already holds the lock
- **`isLocked()`** — `true` if the lock is currently held by _any_ thread

---

## 3. Fairness

- Neither `synchronized` nor the default `ReentrantLock` guarantees fairness.
    - A thread can reacquire the lock repeatedly while another thread starves.
- Pass `true` to the constructor to enable a **fair lock**:

```java
Lock fairLock = new ReentrantLock(true);
```

> [!caution] Trade-off Fairness reduces throughput because lock acquisition takes longer. Only enable it when fairness is actually required.

---

## 4. `lockInterruptibly()`

- Normally, a thread blocked on `.lock()` **cannot** be woken up by calling `.interrupt()` on it.
- `lockInterruptibly()` allows the suspended thread to be interrupted while waiting.
- Must be wrapped in `try/catch (InterruptedException e)`.

```java
try {
    lock.lockInterruptibly();
    // critical section
} catch (InterruptedException e) {
    // cleanup / graceful shutdown
} finally {
    lock.unlock();
}
```

### Use cases

- **Deadlock watchdog** — detect deadlocked threads and interrupt them to recover.
- **Graceful shutdown** — interrupt threads still waiting on a lock so the app can finish cleanly.

---

## 5. `tryLock()` — the most powerful feature

- Attempts to acquire the lock **without blocking**.
- Returns `true` if acquired, `false` immediately if unavailable.

```java
if (lock.tryLock()) {
    try {
        // use shared resource
    } finally {
        lock.unlock();
    }
} else {
    // do something else — lock not acquired
}
```

### Behavior comparison

|Scenario|`lock()`|`tryLock()`|
|---|---|---|
|Lock available|Acquires lock, proceeds|Acquires lock, returns `true`, proceeds|
|Lock unavailable|**Blocks** until released|Returns `false` immediately, never blocks|

> [!note] Key property `tryLock()` **never blocks**, regardless of lock state.

### Use cases

Real-time / latency-sensitive systems where blocking is unacceptable:

- Video/image processing
- High-speed, low-latency trading systems
- UI threads

These need to share a resource safely with other threads **without** risking suspension.

---

## Summary

- `ReentrantLock` = `synchronized` behavior + extra control.
- Key features covered:
    1. **Query methods** — inspect lock state for testing
    2. **`lockInterruptibly()`** — allows externally interrupting a thread suspended on a lock
    3. **`tryLock()`** — conditional, non-blocking lock acquisition
- Always pair `lock()`/`lockInterruptibly()` with `try/finally` to guarantee `unlock()` runs.
