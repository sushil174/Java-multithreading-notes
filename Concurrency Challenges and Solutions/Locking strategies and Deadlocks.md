
## Locking Strategies

When multiple shared resources exist, you must choose between two approaches:

### Coarse-Grained Locking

- **One lock** covers all shared resources
- Simplest to implement and maintain
- **Drawback:** Only one thread can make progress at a time (in the worst case)
- Example: `synchronized` on all methods of a class → single lock for the entire object

### Fine-Grained Locking
- **Separate lock per resource** → more parallelism, less contention
- More complex to manage
- Introduces the risk of **deadlock**

> **Trade-off:** Simplicity vs. Performance

## Deadlock

### What Is It?

A situation where **two or more threads are blocked forever**, each waiting for a resource held by the other — a circular dependency that is usually **unrecoverable**.

### Example Scenario
| Step | Thread 1 | Thread 2 |
|------|----------|----------|
| 1 | Acquires lock on Resource A | — |
| 2 | — | Acquires lock on Resource B |
| 3 | Tries to lock Resource B → **blocked** | Tries to lock Resource A → **blocked** |

Both threads are now stuck indefinitely.

Example code - 

```java
package deadlock;

import java.util.Random;

public class Main {

    public static void main(String[] args) {
        Intersection intersection = new Intersection();
        TrainA trainA = new TrainA(intersection);
        TrainB trainB = new TrainB(intersection);
        Thread trainAThread = new Thread(trainA);
        Thread trainBThread = new Thread(trainB);
        trainAThread.start();
        trainBThread.start();
    }

    public static class TrainB implements Runnable {
        private Intersection intersection;
        private Random random = new Random();

        public TrainB(Intersection intersection) {
            this.intersection = intersection;
        }

        @Override
        public void run() {
            while(true) {
                long sleepingTime = random.nextInt(5);
                try {
                    Thread.sleep(sleepingTime);
                } catch(InterruptedException e) {}
                intersection.takeRoadB();
            }
        }
    }



    public static class TrainA implements Runnable {
        private Intersection intersection;
        private Random random = new Random();

        public TrainA(Intersection intersection) {
            this.intersection = intersection;
        }

        @Override
        public void run() {
            while(true) {
                long sleepingTime = random.nextInt(5);
                try {
                    Thread.sleep(sleepingTime);
                } catch(InterruptedException e) {}
                intersection.takeRoadA();
            }
        }
    }



}

```


## Four Conditions for Deadlock

All four must be true simultaneously for a deadlock to occur:

1. **Mutual Exclusion** — only one thread can hold a resource at a time
2. **Hold and Wait** — a thread holds one resource while waiting for another
3. **Non-Preemptive Allocation** — a resource can only be released voluntarily by the holder
4. **Circular Wait** — Thread A waits for Thread B's resource, and Thread B waits for Thread A's

> **Eliminating even one condition prevents deadlock.**

## How to Avoid Deadlocks

### Best Solution: Enforce Lock Ordering (Avoid Circular Wait)
Acquire locks **in the same order everywhere** in the codebase.

```java
// Thread 1 and Thread 2 both always lock A before B
synchronized(resourceA) {
    synchronized(resourceB) {
        // safe
    }
}
```

- The **release order** does not matter, only the **acquire order**
- Works well when the number of locks is manageable
- Easy to maintain with a small lock count

Solution to above deadlock code - 

```java
    public static class Intersection {
        private Object roadA = new Object();
        private Object roadB = new Object();

        public void takeRoadA() {
            synchronized (roadA) {
                System.out.println("Road A is locked by the thread " + Thread.currentThread().getName());

                synchronized (roadB) {
                    System.out.println("Train is passing on road A");
                    try {
                        Thread.sleep(1);
                    } catch (InterruptedException e) {}
                }
            }
        }

// acquire lock in same order done in takeRoadA

        public void takeRoadB() {
            synchronized (roadA) {
                System.out.println("Road B is locked by the thread " + Thread.currentThread().getName());

                synchronized (roadB) {
                    System.out.println("Train is passing on road B");
                    try {
                        Thread.sleep(1);
                    } catch (InterruptedException e) {}
                }
            }
        }
    }
```


### Other Techniques (for complex systems with many locks)

| Technique                         | Description                                                                        |
| --------------------------------- | ---------------------------------------------------------------------------------- |
| **Watchdog / Deadlock Detection** | A background thread monitors for unresponsive threads and interrupts/restarts them |
| **`tryLock()`**                   | Attempt to acquire a lock without blocking; if unavailable, back off and retry     |

>  The [[Critical Section & Synchronization#^aa3705|synchronized]] keyword does **not** support `tryLock()` or thread interruption while waiting. Use `ReentrantLock` for those features.
