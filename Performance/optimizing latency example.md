# Image Recoloring — Multithreading Practical Example

#multithreading #java #performance #latency

> **Goal:** Recolor an image by replacing gray pixels with a reddish tint. Used to benchmark **single-threaded vs multi-threaded [[Performance Optimization#^0b999e]]latency**.

---

## Project Setup

```java
public static final String SOURCE_FILE = "./resources/many-flowers.jpg";
public static final String DESTINATION_FILE = "./out/many-flowers.jpg";
```

- Input image is read from `resources/`
- Output written to `out/`

---

## Entry Point — `main()`

```java
BufferedImage originalImage = ImageIO.read(new File(SOURCE_FILE));
BufferedImage resultImage = new BufferedImage(originalImage.getWidth(), originalImage.getHeight(), BufferedImage.TYPE_INT_RGB);

recolorSingleThreaded(originalImage, resultImage);

File outputFile = new File(DESTINATION_FILE);
ImageIO.write(resultImage, "jpg", outputFile);
```

- Reads the source image into memory
- Creates a blank result image of the same dimensions
- Calls the recolor method (single or multi-threaded)
- Writes the result to disk

---

## Single-Threaded Recolor

```java
public static void recolorSingleThreaded(BufferedImage originalImage, BufferedImage resultImage) {
    recolorImage(originalImage, resultImage, 0, 0, originalImage.getWidth(), originalImage.getHeight());
}
```

- Processes the **entire image in one call** on the main thread
- Passes the full width and height — no splitting

---

## Multi-Threaded Recolor

```java
public static void recolorMultiThreaded(BufferedImage originalImage, BufferedImage resultImage, int noOfThreads) {
    List<Thread> threads = new ArrayList<>();
    int height = originalImage.getHeight() / noOfThreads;
    int width = originalImage.getWidth();

    for (int i = 0; i < noOfThreads; i++) {
        final int threadIndex = i; // needed for lambda capture
        Thread thread = new Thread(() -> {
            int leftCorner = 0;
            int topCorner = height * threadIndex;
            recolorImage(originalImage, resultImage, leftCorner, topCorner, width, height);
        });
        threads.add(thread);
    }

    for (Thread thread : threads) { thread.start(); }
    for (Thread thread : threads) { thread.join(); }
}
```

**How it works:**

- Splits the image into **horizontal strips** — one strip per thread
- Each thread works on a different `topCorner` (Y offset), same full width
- **Start loop** — launches all threads
- **[[Thread Coordination#^51f6df]] join loop** — main thread waits for ALL threads to finish before continuing


---

## Image Splitting — Visual

```
┌──────────────────────┐  ← topCorner = 0          (Thread 0)
│        Strip 0       │
├──────────────────────┤  ← topCorner = height*1    (Thread 1)
│        Strip 1       │
├──────────────────────┤  ← topCorner = height*2    (Thread 2)
│        Strip 2       │
└──────────────────────┘
```

---

## Iterating Over Pixels — `recolorImage()`

```java
public static void recolorImage(BufferedImage originalImage, BufferedImage resultImage,
                                 int leftCorner, int topCorner, int width, int height) {
    for (int x = leftCorner; x < leftCorner + width && x < originalImage.getWidth(); x++) {
        for (int y = topCorner; y < topCorner + height && y < originalImage.getHeight(); y++) {
            recolorPixel(originalImage, resultImage, x, y);
        }
    }
}
```

- Loops over every pixel in the assigned region
- Boundary checks (`&& x < originalImage.getWidth()`) prevent out-of-bounds on uneven splits
- Calls `recolorPixel()` on each coordinate

---

## Recoloring Logic — `recolorPixel()`

```java
public static void recolorPixel(BufferedImage originalImage, BufferedImage resultImage, int x, int y) {
    int rgb = originalImage.getRGB(x, y);
    int red   = getRed(rgb);
    int green = getGreen(rgb);
    int blue  = getBlue(rgb);

    int newRed, newGreen, newBlue;

    if (isShadeOfGray(red, green, blue)) {
        newRed   = Math.min(255, red + 10);
        newGreen = Math.max(0, green - 80);
        newBlue  = Math.max(0, blue - 20);
    } else {
        newRed   = red;
        newGreen = green;
        newBlue  = blue;
    }

    int newRGB = createRGBFromColors(newRed, newGreen, newBlue);
    setRGB(resultImage, x, y, newRGB);
}
```

**Logic:**

- If pixel is a **shade of gray** → shift it toward red (boost red, reduce green & blue)
- Otherwise → keep the pixel unchanged
- `Math.min/max` clamps values within `[0, 255]`

---

## Gray Detection — `isShadeOfGray()`

```java
public static boolean isShadeOfGray(int red, int green, int blue) {
    return Math.abs(red - green) < 30 
        && Math.abs(red - blue) < 30 
        && Math.abs(blue - green) < 30;
}
```

- A pixel is "gray" if R, G, B are all close to each other (within 30 units)
- Pure gray = R == G == B; this allows a tolerance of ±30

---

## Packing / Unpacking RGB Values

### Extract color channels

```java
public static int getRed(int rgb) {
    return (rgb & 0x00FF0000) >> 16;
}

public static int getGreen(int rgb) {
    return (rgb & 0x0000FF00) >> 8;
}

public static int getBlue(int rgb) {
    return rgb & 0x000000FF;
}
```

RGB is stored as a single `int` in format `0xAARRGGBB`:

- Mask the relevant byte, then bit-shift it down to the 0–255 range

### Build RGB from channels

```java
public static int createRGBFromColors(int red, int green, int blue) {
    int rgb = 0;
    rgb |= blue;           // bits 0–7
    rgb |= green << 8;     // bits 8–15
    rgb |= red   << 16;    // bits 16–23
    rgb |= 0xFF000000;     // bits 24–31: alpha = fully opaque
    return rgb;
}
```

> ⚠️ **Bug in original:** `0xFF00000` is missing a zero — should be `0xFF000000`

### Write pixel to result image

```java
public static void setRGB(BufferedImage image, int x, int y, int rgb) {
    image.getRaster().setDataElements(x, y, image.getColorModel().getDataElements(rgb, null));
}
```

- Uses the raster (raw pixel data) directly for efficiency — faster than `setRGB()`

---

