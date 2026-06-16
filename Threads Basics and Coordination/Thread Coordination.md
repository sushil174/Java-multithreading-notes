## Thread Termination & Daemon Threads

See also - [[Thread Creation]]

### Thread termination - why and when ?

Threads consumes resources even when thread is not doing anything it consumes memory, kernel resources, CPU cycles and cache memory.

If a thread finished its work, but the application is still running, we want to clean up the thread's resources.

If a thread is misbehaving, we want to stop it.

By default, the application will not stop as long as at least one thread is still running.

### Thread.interrupt() 

each thread object has a method called interrupt, before executing from thread A we can send interrupt signal to Thread B , has an attempt to interrupt thread B 

![[Pasted image 20260412005017.png]]

### When can we Interrupt a Thread ?

If the thread is executing a method that throws an InterruptedException

```java
public class Main {
	public static void main(String[] args) {
		Thread thread = new Thread(New BlockingTask());
		
		thread.start();
		
		thread.interrupt();
	}
	
	private static class BlockingTask implements Runnable {
		@Override
		public void run() {
			try {
				Thread.sleep(50000);
			} catch(InterruptedException e) {
				System.out.println("Exiting blocking thread");
			}
		}
	}
}
```

If the thread's code is handling the interrupt signal explicitly

```java
public class Main {
	public static void main(String[] args) {
		Thread thread = new Thread(new LongComputationTask(new BigInteger(200000), new BigInteger(10000000)) 
		
		thread.start();
		
		thread.interrupt();
	}
	
	private static class LongComputationTask implements Runnable {
	
		private BigInteger base;
		private BigInteger power;
		
		public LongComputationTask(BigInteger base, BigInteger power) {
			this.base = base;
			this.power = power;
		}
		@Override
		public void run() {
			System.out.println(base+"^"+power+" = " + pow(base, power));
		}
		
		private BigInteger pow(BigInteger base, BigInteger power) {
			BigInteger result = BigInteger.ONE;
			
			for(BigInteger i = BigInteger.ZERO; i.compareTo(power) != 0; i.add(BigInteger.ONE)) {
				if(Thread.currentThread().isInterrupted) {
					System.out.println("Prematurel interrupted computation");
					return BigInteger.ZERO;
				}
				result = result.multiply(base);
			}
		}
	}
}
```

## Daemon Threads

Background threads that do not prevent the application from exiting if the main thread is terminates

example : File saving thread in a text editor.

Code in worker thread is not under our control, and we do not want it to be block our application from terminating.

example:  Worker thread that uses an external library.

we can make thread a daemon thread is thread.setDaemon(true) method.

```java
public class Main {
	public static void main(String[] args) {
		Thread thread = new Thread(new LongComputationTask(new BigInteger(200000), new BigInteger(10000000)) 
		
		thread.setDaemon(true);
		
		thread.start();
		
		thread.interrupt();
	}
	
	private static class LongComputationTask implements Runnable {
	
		private BigInteger base;
		private BigInteger power;
		
		public LongComputationTask(BigInteger base, BigInteger power) {
			this.base = base;
			this.power = power;
		}
		@Override
		public void run() {
			System.out.println(base+"^"+power+" = " + pow(base, power));
		}
		
		private BigInteger pow(BigInteger base, BigInteger power) {
			BigInteger result = BigInteger.ONE;
			
			for(BigInteger i = BigInteger.ZERO; i.compareTo(power) != 0; i.add(BigInteger.ONE)) {
				result = result.multiply(base);
			}
		}
	}
}
```


## Joining Threads

^51f6df

It makes the **current thread wait until another thread finishes execution**.

```java
public class Main {
	public static void main(String[] args) {
		List<long> inputNumbers = Arrays.asList(0L, 3435L, 34543L, 2334L);
		List<FactorialThread> threads = new ArrayList<>();
		for(long inputNumber : inputNumbers) {
			threads.add(new FactorialThreads(inputNumber));
		}
		
		for(Thread thread : threads) {
			threads.start();
		} 
		
		
		for(Thread thread : threads) {
			threads.join();
		} 
		
		for(int i = 0; i < inputNumbers.size(); i++) {
			FactorialThread factorialThread = threads.get(i);
			if(factorialThread.isFinished()) {
				System.out.println("Factorial of + " + inputNumbers.get(i) + " is " + factorialThread.getResult());
			}
			else {
				System.out.println("The calculation is still in progress");
			}
		}
	}
	
	public static class FactorialThread extends Thread {
		private long inputNumber;
		private BigInteger result = BigInteger.ZERO;
		private boolean isFinished = false;
		
		public FactorialThread(long inputNumber) {
			this.inputNumber = inputNumber;
		}
		
		@Overrite
		public void run() {
			this.result = factorial(inputNumber);
			this.isFinished = true;
		}
		
		public BigInteger factorial(long n) {
			BigInteger tempResult = BigInteger.ONE;
			
			for(long i = n; i > 0; i--) {
				tempResult = tempResult.multiply(new BigInteger(Long.toString(i)));
				return tempResult;
			}
		}
		
		public boolean isFinished() {
			return isFinished;
		}
		
		public BigInteger getResult() {
			return result;
		}
	}

}
```

For given example what if one number is very large, in that case, we need to specify how long do we want to wait we can that that by  passing the time in thread.join().

```java
for(Thread thread : threads) {
	threads.join(2000);
} 
```

not waiting for more that 2 seconds.