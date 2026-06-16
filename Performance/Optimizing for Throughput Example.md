
#multithreading #java #throughput #thread-pool #http-server

> **Goal:** Build an HTTP server that counts word occurrences in a large text file (War & Peace). Used to benchmark throughput with 1 thread vs multiple threads.

---

## Setup

```java
private static final String INPUT_FILE = "resources/throughput/war_and_peace.txt";
private static final int NUMBER_OF_THREADS = 1; // change this to benchmark
```

- Large text file loaded **once into memory** at startup — not re-read per request
- `NUMBER_OF_THREADS` is the variable to tune when benchmarking

---

## Starting the Server

```java
public static void startServer(String text) throws IOException {
    HttpServer server = HttpServer.create(new InetSocketAddress(8000), 0);
    server.createContext("/search", new WordCountHandler(text));
    Executor executor = Executors.newFixedThreadPool(NUMBER_OF_THREADS);
    server.setExecutor(executor);
    server.start();
}
```

- Creates an HTTP server on **port 8000**
- `/search` endpoint is handled by `WordCountHandler`
- Assigns a **FixedThreadPool** as the executor — the server uses this pool to handle incoming requests
- Each incoming request = one task handed to the thread pool queue

> Changing `NUMBER_OF_THREADS` from `1` → `N` (number of cores) is all it takes to go from single-threaded to multi-threaded

---

## Request Handler — `WordCountHandler`

```java
private static class WordCountHandler implements HttpHandler {
    private String text;

    public WordCountHandler(String text) {
        this.text = text;
    }

    @Override
    public void handle(HttpExchange httpExchange) throws IOException {
        String query = httpExchange.getRequestURI().getQuery();
        String[] keyValue = query.split("=");
        String action = keyValue[0];
        String word = keyValue[1];

        if (!action.equals("word")) {
            httpExchange.sendResponseHeaders(400, 0);
            return;
        }

        long count = countWord(word);
        byte[] response = Long.toString(count).getBytes();
        httpExchange.sendResponseHeaders(200, response.length);
        OutputStream outputStream = httpExchange.getResponseBody();
        outputStream.write(response);
        outputStream.close();
    }
}
```

**Request format:** `http://localhost:8000/search?word=peace`

**Flow:**

1. Parse query string → split on `=` to get key and value
2. Validate action is `"word"` → return `400` if not
3. Count occurrences of the word in the text
4. Send count back as plain text with `200 OK`

---

## Word Counting Logic — `countWord()`

```java
private long countWord(String word) {
    long count = 0;
    int index = 0;
    while (index >= 0) {
        index = text.indexOf(word, index);
        if (index >= 0) {
            count++;
            index++;
        }
    }
    return count;
}
```

- Uses `indexOf(word, fromIndex)` to scan through the text
- Each time a match is found → increment count, move index forward by 1
- Loop ends when `indexOf` returns `-1` (no more matches)
- This is the **CPU-heavy part** — the bottleneck being parallelized

---

## How Throughput Scales

```
NUMBER_OF_THREADS = 1   →  requests handled one at a time
NUMBER_OF_THREADS = N   →  N requests handled simultaneously
```

- Each HTTP request is **fully independent** — no shared mutable state between requests
- The `text` field is **read-only** after startup — safe to share across threads without synchronization
- Perfect use case for thread pool — tasks are independent, CPU-bound, uniform in size

---

## Full Flow Diagram

```
Client Request
     │
     ▼
HttpServer (port 8000)
     │
     ▼
[ Task Queue ]
     │
     ├──→ Thread 1 → countWord() → response
     ├──→ Thread 2 → countWord() → response
     └──→ Thread N → countWord() → response
```

---

## Key Takeaways

- The text is loaded once and **shared (read-only)** across all threads — no race condition
- The thread pool handles **request queuing automatically** — no manual queue needed
- This is a textbook example of throughput improvement: same task, more threads, more requests/sec
- To benchmark: send concurrent requests and measure requests/second at `N=1` vs `N=cores`

> See also: [[Optimizing for Throughput]] — theory behind this example