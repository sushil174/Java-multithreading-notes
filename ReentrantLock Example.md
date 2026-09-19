
## ReentrantLock: `tryLock()` vs `lock()` in a Real-Time UI

## 1. The shared resource: `PriceContainer`

Both threads touch this object, so it needs a lock. The important design decision: the user must never see a **mix** of old and new prices across assets — e.g. an updated BTC price next to a stale ETH price. That's a **consistency requirement**, not just a data-race issue: all five prices must update **atomically as a group**.

```java
public static class PriceContainer {
    private Lock lockObject = new ReentrantLock();

    private double bitcoinPrice;
    private double etherPrice;
    private double litecoinPrice;
    private double bitcoinCashPrice;
    private double ripplePrice;

    public Lock getLockObject() {
        return lockObject;
    }
    // ... standard getters/setters for each price
}
```

> [!note] Why a `Lock` field and not `synchronized`? Using the explicit `java.util.concurrent.locks.Lock` API (rather than a `synchronized` block) is what makes `tryLock()` available — that's the whole point of this example.

---

## 2. The worker thread: `PriceUpdater`

```java
public static class PriceUpdater extends Thread {
    private PriceContainer priceContainer;
    private Random random = new Random();

    public PriceUpdater(PriceContainer priceContainer) {
        this.priceContainer = priceContainer;
    }

    @Override
    public void run() {
        while (true) {
            priceContainer.getLockObject().lock();

            try {
                try {
                    Thread.sleep(1000); // simulate network call / heavy computation
                } catch (InterruptedException e) {
                }

                priceContainer.setBitcoinPrice(random.nextInt(20000));
                priceContainer.setEtherPrice(random.nextInt(20000));
                priceContainer.setLitecoinPrice(random.nextInt(20000));
                priceContainer.setBitcoinCashPrice(random.nextInt(20000));
                // (ripple price update omitted in source — see note below)
            } finally {
                priceContainer.getLockObject().unlock();
            }

            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
            }
        }
    }
}
```

> [!important] Uses the **blocking** `lock()`, not `tryLock()` The worker thread isn't time-sensitive to the user, so it's fine for it to block waiting for the lock. It:
> 
> 1. Acquires the lock
> 2. Simulates a slow operation (`Thread.sleep(1000)`) — deliberately done **while holding the lock**, to later demonstrate what happens to the UI thread under lock contention
> 3. Updates all five prices together — the atomic "all or nothing" update
> 4. Releases the lock (`finally` block — the standard safe-unlock pattern)
> 5. Sleeps another 2s before the next cycle

---

## 3. The UI thread: where `tryLock()` comes in

```java
AnimationTimer animationTimer = new AnimationTimer() {
    @Override
    public void handle(long now) {
        if (pricesContainer.getLockObject().tryLock()) {
            try {
                Label bitcoinLabel = cryptoLabels.get("BTC");
                bitcoinLabel.setText(String.valueOf(pricesContainer.getBitcoinPrice()));

                Label etherLabel = cryptoLabels.get("ETH");
                etherLabel.setText(String.valueOf(pricesContainer.getEtherPrice()));

                Label litecoinLabel = cryptoLabels.get("LTC");
                litecoinLabel.setText(String.valueOf(pricesContainer.getLitecoinPrice()));

                Label bitcoinCashLabel = cryptoLabels.get("BCH");
                bitcoinCashLabel.setText(String.valueOf(pricesContainer.getBitcoinCashPrice()));

                Label rippleLabel = cryptoLabels.get("XRP");
                rippleLabel.setText(String.valueOf(pricesContainer.getRipplePrice()));
            } finally {
                pricesContainer.getLockObject().unlock();
            }
        }
    }
};
```

> [!important] The key idea of this whole lecture `AnimationTimer.handle()` is called on **every rendered frame** (e.g. 30×/second). The UI thread **must never block or get suspended**, or the whole app freezes/stutters.
> 
> - `tryLock()` attempts to acquire the lock and **returns immediately** — `true` if it succeeded, `false` if the lock is currently held by someone else.
> - If it fails (`false`), the UI thread simply **skips updating the labels this frame** and moves on — no waiting, no freeze. It'll just try again next frame.
> - If it succeeds, it updates all 5 labels together (consistent snapshot) and releases the lock in `finally`.

```text
lock()      → "I will wait here until I get the lock."       (blocking)
tryLock()   → "Let me check if I can get the lock right now.  (non-blocking)
               If not, I'll move on and try again later."
```

---

## 4. Why this matters: the demo results

> [!success] With `tryLock()` (as shown above)
> 
> - The background color animation stays smooth.
> - Mouse clicks on asset names still respond instantly (red/blue toggle).
> - Prices update as often as the lock happens to be free — even when the worker thread is artificially made to **hold the lock for 5 seconds at a time**, the app stays responsive; prices just update _less frequently_.

> [!warning] With plain `lock()` in the UI thread instead If the animation timer's `handle()` used the blocking `lock()` call instead of `tryLock()`:
> 
> - The UI thread blocks every time the worker thread is mid-update.
> - Result: laggy background animation, and the classic **"circle of death"** (spinning beachball) — the app looks frozen/unresponsive as soon as it starts.

**Takeaway:** `tryLock()` lets a time-sensitive thread stay atomic (all reads happen together, safely) _without_ sacrificing responsiveness — it trades "always up to date" for "never blocks."

---

## 5. JavaFX scaffolding (secondary to the concurrency lesson)

The rest of the code is UI plumbing — not the focus of the lecture, but here for reference:

|Method|Purpose|
|---|---|
|`createGrid()`|Creates a `GridPane` to lay out asset name/price pairs in a table|
|`createCryptoPriceLabels()`|Builds a `Label` per asset (BTC, ETH, LTC, BCH, XRP), keyed in a `Map<String, Label>`|
|`addLabelsToGrid()`|Populates the grid; adds mouse handlers so asset names flash red on press, blue on release|
|`createBackgroundRectangleWithAnimation()`|A `Rectangle` with a looping `FillTransition` (light green ↔ light blue every second) — visual proof the UI thread is alive and unblocked|
|`addWindowResizeListener()`|Keeps the background rectangle sized to the window|

Entry point: `start(Stage)` — JavaFX's equivalent of `run()` for the UI thread, invoked after `launch(args)`.

---

## 6. Mental model to remember

> [!abstract] When to use which lock method

```text
lock()
------
Use when: the calling thread CAN AFFORD to wait.
Example: background worker thread fetching/updating data.
Behavior: blocks until the lock is free.


tryLock()
---------
Use when: the calling thread must NEVER be suspended.
Example: UI/render thread, real-time event loop.
Behavior: returns immediately (true/false); caller decides
what to do on failure — typically "skip this cycle."
```

> [!question] Engineering judgment call The real skill isn't just knowing `tryLock()` exists — it's deciding **which thread in your system can tolerate blocking and which can't**, and picking the lock strategy accordingly per thread.

---

## 7. Source code (as provided)

```java
package locks.reenteranlock;

import javafx.animation.AnimationTimer;
import javafx.animation.FillTransition;
import javafx.animation.Timeline;
import javafx.application.Application;
import javafx.beans.value.ChangeListener;
import javafx.event.EventHandler;
import javafx.geometry.Pos;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.layout.GridPane;
import javafx.scene.layout.StackPane;
import javafx.scene.paint.Color;
import javafx.scene.shape.Rectangle;
import javafx.stage.Stage;
import javafx.util.Duration;

import java.util.Random;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

public class Main extends Application {
    public static void main(String[] args) {
        launch(args);
    }

    @Override
    public void start(Stage primaryStage) {
        primaryStage.setTitle("Cryptocurrency Prices");

        GridPane grid = createGrid();
        Map<String, Label> cryptoLabels = createCryptoPriceLabels();

        addLabelsToGrid(cryptoLabels, grid);

        double width = 300;
        double height = 250;

        StackPane root = new StackPane();

        Rectangle background = createBackgroundRectangleWithAnimation(width, height);

        root.getChildren().add(background);
        root.getChildren().add(grid);

        primaryStage.setScene(new Scene(root, width, height));

        PriceContainer pricesContainer = new PriceContainer();

        PriceUpdater priceUpdater = new PriceUpdater(pricesContainer);

        AnimationTimer animationTimer = new AnimationTimer() {
            @Override
            public void handle(long now) {
                if (pricesContainer.getLockObject().tryLock()) {
                    try {
                        Label bitcoinLabel = cryptoLabels.get("BTC");
                        bitcoinLabel.setText(String.valueOf(pricesContainer.getBitcoinPrice()));

                        Label etherLabel = cryptoLabels.get("ETH");
                        etherLabel.setText(String.valueOf(pricesContainer.getEtherPrice()));

                        Label litecoinLabel = cryptoLabels.get("LTC");
                        litecoinLabel.setText(String.valueOf(pricesContainer.getLitecoinPrice()));

                        Label bitcoinCashLabel = cryptoLabels.get("BCH");
                        bitcoinCashLabel.setText(String.valueOf(pricesContainer.getBitcoinCashPrice()));

                        Label rippleLabel = cryptoLabels.get("XRP");
                        rippleLabel.setText(String.valueOf(pricesContainer.getRipplePrice()));
                    } finally {
                        pricesContainer.getLockObject().unlock();
                    }
                }
            }
        };

        addWindowResizeListener(primaryStage, background);

        animationTimer.start();

        priceUpdater.start();

        primaryStage.show();
    }

    private void addWindowResizeListener(Stage stage, Rectangle background) {
        ChangeListener<Number> stageSizeListener = ((observable, oldValue, newValue) -> {
            background.setHeight(stage.getHeight());
            background.setWidth(stage.getWidth());
        });
        stage.widthProperty().addListener(stageSizeListener);
        stage.heightProperty().addListener(stageSizeListener);
    }

    private Map<String, Label> createCryptoPriceLabels() {
        Label bitcoinPrice = new Label("0");
        bitcoinPrice.setId("BTC");

        Label etherPrice = new Label("0");
        etherPrice.setId("ETH");

        Label liteCoinPrice = new Label("0");
        liteCoinPrice.setId("LTC");

        Label bitcoinCashPrice = new Label("0");
        bitcoinCashPrice.setId("BCH");

        Label ripplePrice = new Label("0");
        ripplePrice.setId("XRP");

        Map<String, Label> cryptoLabelsMap = new HashMap<>();
        cryptoLabelsMap.put("BTC", bitcoinPrice);
        cryptoLabelsMap.put("ETH", etherPrice);
        cryptoLabelsMap.put("LTC", liteCoinPrice);
        cryptoLabelsMap.put("BCH", bitcoinCashPrice);
        cryptoLabelsMap.put("XRP", ripplePrice);

        return cryptoLabelsMap;
    }

    private GridPane createGrid() {
        GridPane grid = new GridPane();
        grid.setHgap(10);
        grid.setVgap(10);
        grid.setAlignment(Pos.CENTER);
        return grid;
    }

    private void addLabelsToGrid(Map<String, Label> labels, GridPane grid) {
        int row = 0;
        for (Map.Entry<String, Label> entry : labels.entrySet()) {
            String cryptoName = entry.getKey();
            Label nameLabel = new Label(cryptoName);
            nameLabel.setTextFill(Color.BLUE);
            nameLabel.setOnMousePressed(event -> nameLabel.setTextFill(Color.RED));
            nameLabel.setOnMouseReleased((EventHandler) event -> nameLabel.setTextFill(Color.BLUE));

            grid.add(nameLabel, 0, row);
            grid.add(entry.getValue(), 1, row);

            row++;
        }
    }

    private Rectangle createBackgroundRectangleWithAnimation(double width, double height) {
        Rectangle backround = new Rectangle(width, height);
        FillTransition fillTransition = new FillTransition(Duration.millis(1000), backround, Color.LIGHTGREEN, Color.LIGHTBLUE);
        fillTransition.setCycleCount(Timeline.INDEFINITE);
        fillTransition.setAutoReverse(true);
        fillTransition.play();
        return backround;
    }

    @Override
    public void stop() {
        System.exit(0);
    }

    public static class PriceContainer {
        private Lock lockObject = new ReentrantLock();

        private double bitcoinPrice;
        private double etherPrice;
        private double litecoinPrice;
        private double bitcoinCashPrice;
        private double ripplePrice;

        public Lock getLockObject() {
            return lockObject;
        }

        public void setLockObject(Lock lockObject) {
            this.lockObject = lockObject;
        }

        public double getBitcoinPrice() {
            return bitcoinPrice;
        }

        public void setBitcoinPrice(double bitcoinPrice) {
            this.bitcoinPrice = bitcoinPrice;
        }

        public double getEtherPrice() {
            return etherPrice;
        }

        public void setEtherPrice(double etherPrice) {
            this.etherPrice = etherPrice;
        }

        public double getLitecoinPrice() {
            return litecoinPrice;
        }

        public void setLitecoinPrice(double litecoinPrice) {
            this.litecoinPrice = litecoinPrice;
        }

        public double getBitcoinCashPrice() {
            return bitcoinCashPrice;
        }

        public void setBitcoinCashPrice(double bitcoinCashPrice) {
            this.bitcoinCashPrice = bitcoinCashPrice;
        }

        public double getRipplePrice() {
            return ripplePrice;
        }

        public void setRipplePrice(double ripplePrice) {
            this.ripplePrice = ripplePrice;
        }
    }

    public static class PriceUpdater extends Thread {
        private PriceContainer priceContainer;
        private Random random = new Random();

        public PriceUpdater(PriceContainer priceContainer) {
            this.priceContainer = priceContainer;
        }

        @Override
        public void run() {
            while (true) {
                priceContainer.getLockObject().lock();

                try {
                    try {
                        Thread.sleep(1000);
                    } catch (InterruptedException e) {
                    }

                    priceContainer.setBitcoinPrice(random.nextInt(20000));
                    priceContainer.setEtherPrice(random.nextInt(20000));
                    priceContainer.setLitecoinPrice(random.nextInt(20000));
                    priceContainer.setBitcoinCashPrice(random.nextInt(20000));

                } finally {
                    priceContainer.getLockObject().unlock();
                }

                try {
                    Thread.sleep(2000);
                } catch (InterruptedException e) {
                }
            }
        }
    }
}
```

