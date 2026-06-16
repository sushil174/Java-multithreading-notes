
### What is a Resource -

A resource in scope of a computer program is something that represents data or state. These can be simple Variables, data structure objects such as arrays, collections or maps, objects that represent files, connections to the network or databases, message or work queues etc.

### What is the problem of sharing resources ?

```java
package race.condtion;

import java.sql.SQLOutput;

public class Main {

    public static void main(String[] args) throws InterruptedException {
        InventoryCounter inventoryCounter = new InventoryCounter();
        IncrementingThread incrementingThread = new IncrementingThread(inventoryCounter);
        DecrementingThread decrementingThread = new DecrementingThread(inventoryCounter);

        incrementingThread.start();
        decrementingThread.start();

        incrementingThread.join();
        decrementingThread.join();

        System.out.println("We currently have " + inventoryCounter.getItems() + " items.");
    }

    public static class IncrementingThread extends Thread {
        private InventoryCounter inventoryCounter;

        public IncrementingThread(InventoryCounter inventoryCounter) {
            this.inventoryCounter = inventoryCounter;
        }

        @Override
        public void run() {
            for(int i = 0; i < 1000; i++) {
                inventoryCounter.increment();
            }
        }
    }

    public static class DecrementingThread extends Thread {
        private InventoryCounter inventoryCounter;

        public DecrementingThread(InventoryCounter inventoryCounter) {
            this.inventoryCounter = inventoryCounter;
        }

        @Override
        public void run() {
            for(int i = 0; i < 1000; i++) {
                inventoryCounter.decrement();
            }
        }
    }

    public static class InventoryCounter {
        private int items = 0;

        public void increment() {
            items++;
        }

        public void decrement() {
            items--;
        }

        public int getItems() {
            return items;
        }
    }
}
```

We expect the final value of `items` to be `0` because:  

- 1000 increments are performed  
- 1000 decrements are performed  
  
But due to race conditions, the actual output may not always be `0`.

### The Core Problem

- InventoryCounter is a shared object.
  - The items members is shared between two threads.

- items++ and items-- are happening same time and are not atomic operations

### Atomic Operation 

^f0acdb

- An operation or a set of operations is considered atomic, if it appears to the rest of the system as if it occurred at once.
- Single step - "all or nothing".
- No intermediate states.

items++ is not atomic operation it consists of three separate steps :
 1. Get the current value of items
 2. Increment current value by 1
 3. Store the result into items
 
 Same for items--

![[Pasted image 20260615233810.png]]