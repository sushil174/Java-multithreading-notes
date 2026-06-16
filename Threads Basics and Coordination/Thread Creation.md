### All the threads related methods are encapsulated in Thread class

For creating new thread we create new thread object.
We also need to pass an object of a class that implements runnable interface in thread object
Start thread by calling .start() method on thread object
We can also set name of thread using .setName()  method, also we can set its priority using setPriority() method

example - 

```java  
public class Main {
	public static void main(String[] args) throws InterruptedException {
		Thread thread = new Thread(new Runnable() {
			@Override
			public void run() {
				System.out.println(Thread.currentThread().getName());
			}
		});
		
		thread.start();
	}  
}  
```

Unchecked exceptions happens in java can bring down the whole thread unless we catch them explicitly and handles them

we can do that using  thread.setUnchaughtExceptionHandler()

```java  
public class Main {
	public static void main(String[] args) throws InterruptedException {
		Thread thread = new Thread(new Runnable() {
			@Override
			public void run() {
				System.out.println(Thread.currentThread().getName());
			}
		});
		
		thread.setName("Misbehaving thread");
		
		thread.setUncaughtExceptionHandler(new Thread.UncaughtExceptionHandler() {
			@Override 
			public void uncaugthException(Thread t, Throwable e) {
				System.out.println("A critical error happened in thread" + t.getName() + "th error is" + e.getMessage());
			}
		});
		
		thread.start();
	}  
}  
```

Another way to create a thread is instead of creating separate object of thread and another object for Runnable we can directly create a new class that extends the Thread class

example - 

```java  
public class Main {
	public static void main(String[] args) throws InterruptedException {
		Thread thread = new NewThread();
		
		thread.start();
	} 
	
	
	private static class NewThread extends Thread {
		@Override
		public void run() {
			System.out.println("hello from " + this.currentThread().getName());
		}
	} 
}  

```

The big example - 

```java  
public class Main {
	
	public static final int MAX_PASSWORD = 9999;

	public static void main(String[] args) throws InterruptedException {
		Random random = new Random();
		
		Vault vault = new Vault(random.nextInt(MAX_PASSWORD));
		
		List<Thread> threads = new ArrayList<>();
	    threads.add(new AscendingHackerThread(vault));
	    threads.add(new DescendingHackerThread(vault));
	    threads.add(new PoliceThread());
	    
	    for(Thread thread: threads) {
		    thread.start();
	    }
	}
	
	private static class Vault {
		private int password;
		public Vault(int password) {
			this.password = password;
		}
		
		public boolean isCorrectPassword(int guess) {
			try {
				Thread.sleep(5);
			} catch(InterruptedException e) {
			}
			return this.passowrd == guess; 
		} 
	} 
	
	private static abstract class HackerThread extends Thread {
		protected Vault vault;
		
		public HackerThread(Vault vault) {
			this.vault = vault;
			this.setName(this.getClass().getSimpleName());
			this.setPriority(Thread.MAX_PRIORITY);
		}
		
		@Override
		public void start() {
			System.out.println("Starting thread " + this.getName());
		}
	}
	
	
	private static class AscendingHackerThread extends HackerThread {
		public AscendingHackerThread(Vault vault) {
			super(vault);
		}
		
		@Override
		public void run() {
			for(int guess = 0; guess < MAX_PASSWORD; guess++) {
				if(vault.isCorrectPassword(guess)) {
					System.out.println(this.getName() + "guessed the password + " + guess);
					System.exit(0);
				}
			}
		}
	}
	
	
	private static class DescendingHackerThread extends HackerThread {
		public DescendingHackerThread(Vault vault) {
			super(vault);
		}
		
		@Override
		public void run() {
			for(int guess = MAX_PASSWORD; guess >= 0; guess--) {
				if(vault.isCorrectPassword(guess)) {
					System.out.println(this.getName() + "guessed the password + " + guess);
					System.exit(0);
				}
			}
		}
	}
	
	
	private PoliceThread extends Thread {
		@Override 
		public void run() {
			for(int i = 10; i > 0; i--) {
				try {
					Thread.sleep(1000);
				} catch (InterruptedException e) {
				}
				
				System.out.println(i);
			} 
			System.out.println("Gave over for you hackers");
			Sytem.exit(0);
		}
	}
	
}  

```