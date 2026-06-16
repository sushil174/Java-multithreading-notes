
### Which operations are atomic 

All reference assignments are atomic
we can get and set references to objects atomically

e.g. 
Object a = new Object();
Object b = new Object();
a = b; // atomic

That's a big deal because now we know that all our getters and setters that get or set references to erase a strings or any objects do that atomically.

All assignments to primitive types are safe **except long and double**.

long and double are exception because there are 64 bits. and for them java does not provide any guarantees. even if your computer is 64 bit computer.

It is completely possible that a write to a long or double will actually be completed in two operations by the CPU one, write to the lower 32 bits and another to the upper 32 bits.

Fortunately java provides us with solution. 

We declare long and double variables with **volatile** keyword, reads and writes from those variables are thread safe and atomic.

### Metrics

Very frequently when we run applications in productions, we need to measure how long, certain important operations or pieces of code take. the length of those operations can depend on the client's input data, the environments such as the hardware or the operating system

Its important for us to capture the duration of those operations in order for us to identify performance issues and optimize the customer's experience.

```java
package atomic.operations;

import java.util.Random;

public class Main {

    public static void main(String[] args) {
        Metrics metrics = new Metrics();
        BusinessLogic businessLogic1 = new BusinessLogic(metrics);
        BusinessLogic businessLogic2 = new BusinessLogic(metrics);
        MetricsPrinter metricsPrinter = new MetricsPrinter(metrics);

        businessLogic1.start();
        businessLogic2.start();
        metricsPrinter.start();

    }

    public static class MetricsPrinter extends Thread {
        private Metrics metrics;

        public MetricsPrinter(Metrics metrics) {
            this.metrics = metrics;
        }

        @Override
        public void run() {
            while(true) {
                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    throw new RuntimeException(e);
                }

                double currentAverage = metrics.getAverage();
                System.out.println("Current average is " + currentAverage);
            }
        }
    }



    public static class BusinessLogic extends Thread {
        private Metrics metrics;
        private Random random = new Random();

        public BusinessLogic(Metrics metrics) {
            this.metrics = metrics;
        }

        @Override
        public void run() {

            while (true) {
                long start = System.currentTimeMillis();

                try {
                    Thread.sleep(random.nextInt(10)); // we simulate the business logic which in this case thread sleep for some random time.
                } catch (InterruptedException e) {
                    throw new RuntimeException(e);
                }

                long end = System.currentTimeMillis();
                metrics.addSample(end - start);
            }
        }
    }

    public static class Metrics {
        private long count = 0;
        volatile double average = 0.0;

        public synchronized void addSample(long sample) {
            double currentSum = average * count;
            count++;
            average = (currentSum + sample) / count;
        }

        public double getAverage() {
            return average;
        }
    }

}


```



