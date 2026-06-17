### The concurrency Problem

- Two threads sharing the items counter.
- Both threads are reading and modifying that counter in the same time.
- The operations were not [[Resource Sharing and Introduction to the Critical Sections#^f0acdb|atomic]]

### Critical Section

```java
void aggregateFunction() {
	operation1();
	operation2();
	operation3();
}
```

Generally speaking, we would like to perform a set of operations in such a way that they will all appear as a single atomic operation, and no two threads can be performing those operations simultaneously.

```java
void aggregateFunction() {
	// enter critical section
	operation1();
	operation2();
	operation3();
	// exit critical section
}
```

Lets call this section of code that we must protect from concurrent execution a critical section with entry point and exit point.

There is no thread currently executing the critical section. Then that thread can enter it and execute operations one, two and three.

If another thread comes in and is trying to enter the critical section while there is a thread already in it, it will be denied access and it will be suspended until the first thread exits the critical section.

Once the first thread crosses the exit point of critical section, the second thread can enter the critical section.

### Synchronized

^aa3705

- Locking mechanism 
- Used to restrict the access to a critical section or entire method to a single thread at a time.

The first way to use synchronized in java is to declare one or two methods in a class using synchronized keyword.

```java
public class ClassWithCriticalSections {

	public synchronized method1() {
	
	}
	
	public synchronized method2() {
	
	}
}
```

If thread A is executing method one, thread B is deprived from executing both method one and two. That's because synchronized is applied per object. A term for that is a monitor.

The second way to use the synchronized keyword is to define the block of code. We consider a critical section and use the synchronized keyword to restrict access only to that section, Without making the entire method synchronized.

For that, we first need to create a object to synchronize on, which will serve as a lock that can really be any object.

```java
public class ClassWithCriticalSections {
	Object lockingObject = new Object();
	public void method1() {
		synchronized(lockingObject) {
			// critical section
		}
	}
}
```
