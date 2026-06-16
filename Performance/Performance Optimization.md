# Multithreaded Applications Performance - Introduction

#multithreading #performance #concurrency #java

## What is Performance?

> Performance is a broad term — always define the metric for your specific use case before optimizing.

### Examples by Use Case

|Use Case|Performance Metric|Why|
|---|---|---|
|High-speed trading system|**Latency** (time)|Faster transaction = better|
|Video player|**Frame rate precision / low jitter**|Showing 1000fps instead of 30fps is useless|
|ML batch processing (24h cycle)|**Throughput**|More data ingested = better prediction|

---

## The Two Main Metrics

### Latency

^0b999e

- Time to completion of a **single task**
- Measured in **units of time** (ms, µs, etc.)

### Throughput

^2af198

- Amount of tasks completed in a **given period**
- Measured in **tasks / unit of time**

>  These are **independent** metrics. Improving one may not improve the other — and can sometimes hurt it.

---

## Reducing Latency with Multithreading

### The Theory

1. Break a single task into **N independent sub-tasks**
2. Run them **in parallel** on different threads
3. Aggregate results

**Theoretical goal:** Latency = `T / N`

---

## Key Questions to Answer

### 1. What is the optimal N (number of threads)?

**Answer: Number of threads ≈ Number of CPU cores**

- True parallelism only happens when tasks run on **different cores**
- OS will schedule threads optimally if cores are available
- Adding **more threads than cores is counterproductive** → causes:
    - Context switches
    - Poor cache performance
    - Extra memory consumption

**Caveats:**

- Formula assumes threads are always **runnable** (no I/O, no blocking calls)
- Assumes no other significant processes running on the system
- Most modern CPUs use **hyper-threading** (1 physical core = 2 logical threads), so perfect parallelism is never 100% achievable — but you can get close

---

### 2. What is the cost of breaking & aggregating tasks?

**Inherent overhead includes:**

- Splitting the task into segments
- Creating threads + passing tasks to them
- OS scheduling time before threads actually start
- Waiting for the **slowest** sub-task to finish
- Time for the aggregating thread to wake up
- Cost of aggregating results into a final output

**Implication (from the graph):**

```
Latency
  |         /  single-threaded (linear)
  |        /
  |-------/----  multithreaded (flat penalty + slope)
  |      /
  |_____/___________________________> Task size
        ↑
   Break-even point
```

- Multithreaded solution has a **constant overhead penalty**
- Only worth it when the task is **large enough** to exceed the break-even point
-  **Small/trivial tasks → don't parallelize**

---

### 3. Can every task be broken into sub-tasks?

**No.** Tasks fall into three categories:

|Type|Description|
|---|---|
|**Fully parallelizable**|Easily split into independent sub-tasks|
|**Unbreakable**|Must run sequentially on a single thread, start to finish|
|**Partially parallelizable**|Most common — some parts parallel, some sequential|

---

## Summary

- [[Performance]] must be defined per use case — latency, throughput, jitter, etc.
- Two main metrics covered in this course: **Latency** and **Throughput**
- Latency can be reduced by parallelizing tasks across threads
- Optimal thread count ≈ number of CPU cores (assuming no I/O blocking)
- Parallelization has inherent overhead — only beneficial for sufficiently large tasks
- Not all tasks can be parallelized

---

## Example of Optimizing latency 

We are going to write a multithreaded image recolor program 

```java  

public class Main {
	
	public static final String SOURCE_FILE = "./resources/many-flowers.jpg";
	public static final String DESTINATION_FILE = "./out/many-flowers.jpg";	
	
	public static void main(String[] args) {
		
		BufferedImage originalImage = ImageIO.read(new File(SOURCE_FILE));
		BufferedImage resultImage = new BufferedImage(originalImage.getWidth(), originalImage.getHeight(), BufferedImage.TYPE_INT_RGB);	
		recolorSingleThreaded(originalImage, resultImage);
		File outputFile = new File(DESTINATION_FILE);
		imageIO.write(resultImage, "jpg", outputFile);
	}
	
	public static void recolorSingleThreaded(BufferedImage originalImage, BufferedImage resultImage) {
		recolorImage(originalImage, resultImage, 0, 0, originalImage.getWidth(), originalImage.getHeight());
	}
	
	
	
	public static void recolorMultiThreaded(BufferedImage originalImage, BufferedImage resultImage, int noOfThreads) {
		List<Thread> threads = new ArrayList<>();
		int height = originalImage.getHeight() / noOfThreads;
		int width = originalImage.getWidth();
		
		for(int i = 0; i < noOfThreads; i++) {
			
			Thread thread = new Thread(() -> {
				int leftCorner = 0;
				int topCorner = height * i;
				recolorImage(originalImage, resultImage, leftCorner, topCorner, width, height);
			});
			threads.add(thread);
		}
		
		
		for(Thread thread : threads) {
			thread.start();
		}
		
		
		for(Thread thread : threads) {
			thread.join();
		}
	}
	
	
	
	public static void recolorImage(BufferedImage originalImage, BufferedImage resultImage, int leftCorner, int topCorner, int width, int height) {
		for(int x = leftCorner; x < leftCorner + width && x < originalImage.getWidth(); x++) {
			for(int y = topCorner; y < topCorner + height && y < originalImage.getHeight(); y++) {
				recolorPixel(originalImage, resultImage, x, y);
			}
		}
	}
	
	
	public static void recolorPixel(BufferedImage originalImage, BufferedImage resultImage, int x, int y) {
		int rgb = originalImage.getRGB(x, y);
		int red = getRed(rgb);
		int blue = getBlue(rgb);
		int green = getGreen(rgb);
		
		int newRed;
		int newBlue;
		int newGreen;
		
		if(isShadeOfGray(red, green, blue)) {
			newRed = Math.min(255, red + 10);
			newGreen = Math.max(0, green - 80);
			newBlue = Math.max(0, blue - 20);	
		} else {
			newRed = red;
			newBlue = blue;
			newGreen = green;
		}
		
		int newRGB = createRGBFromColors(newRed, newGreen, newBlue);
		setRGB(resultImage, x, y, newRGB);
	}
	
	
	public static void setRGB(BufferedImage image, int x, int y, int rgb) {
		image.getRaster().setDataElements(x, y, image.getColorMode().getDataElements(rgb, null));
	}
	
	public static boolean isShadeOfGray(int red, int green, int blue) {
		return Math.abs(red - green) < 30 && Math.abs(red - blue) < 30 && Math.abs(blue - green) < 30;
	}
	
	public static int createRGBFromColors(int red, int green, int blue) {
		int rgb = 0;
		rgb |= blue;
		rgb |= green << 8;
		rgb |= red << 16;
		
		
		rgb |= 0xFF00000;
		return rgb;
	}
	
	public static int getRed(int rgb) {
		return (rbg & 0x00F0000) >> 16;
	}
	
	public static int getBlue(int rgb) {
		return rbg & 0x000000FF;
	}
	
	public static int getGreen(int rgb) {
		return (rbg & 0x0000FF00) >> 8;
	}

}

```