# Chapter 24: Server-Sent Events (SSE)

## 1. The Polling Problem

Your monitoring dashboard needs live metrics. CPU usage. Memory. Active connections. The numbers change every few seconds.

The obvious solution: poll. A timer fires every three seconds. The browser sends a GET request. The server queries the database. The server responds. The browser updates the page. Repeat.

That works. It also wastes resources. Nineteen out of twenty polls return the same data. Each one opens a connection, sends headers, waits for a response, and closes the connection. The server does the same work whether the data changed or not.

WebSocket solves this. A persistent, bi-directional connection. The server pushes when data changes. But WebSocket is designed for two-way communication. Chat rooms. Collaborative editing. Live gaming. Your dashboard only needs one direction: server to client.

Server-Sent Events (SSE) is the middle ground. One-way streaming over plain HTTP. The server pushes. The client listens. The browser reconnects automatically if the connection drops. No upgrade handshake. No special protocol. Just HTTP with a twist.

---

## 2. What SSE Is

HTTP works like this:

```
Client: "Give me /api/metrics"
Server: "Here are the metrics" (connection closes)
Client: "Give me /api/metrics" (new connection, 3 seconds later)
Server: "Here are the metrics" (connection closes)
```

WebSocket works like this:

```
Client: "Upgrade to WebSocket on /ws/metrics"
Server: "Upgrade accepted. Connection open."
Client: "Subscribe to CPU metrics"
Server: "CPU: 42%"
Server: "CPU: 38%"  (pushed at any time)
Client: "Unsubscribe"
```

SSE works like this:

```
Client: "Give me /events (keep the connection open)"
Server: "data: CPU 42%"
Server: "data: CPU 38%"  (pushed, no client request)
Server: "data: CPU 45%"  (keeps flowing)
Client: (just listens)
```

The key differences:

| Feature | HTTP Polling | WebSocket | SSE |
|---------|-------------|-----------|-----|
| Direction | Client to server | Both ways | Server to client |
| Connection | New each time | Persistent | Persistent |
| Protocol | HTTP | WebSocket (upgrade) | HTTP |
| Auto-reconnect | No | No (manual) | Yes (built-in) |
| Binary data | Yes | Yes | No (text only) |
| Browser support | Universal | Universal | Universal (except IE) |
| Complexity | Simple | Moderate | Simple |

SSE uses plain HTTP. No protocol upgrade. No special server support. The server sets `Content-Type: text/event-stream` and keeps the connection open. The browser's `EventSource` API handles reconnection, event parsing, and last-event-ID tracking.

---

## 3. Your First Stream

The examples in this chapter use file-based routes (Chapter 2): the folder path is the URL, and the file name is the HTTP method. Create `src/routes/events/get.ts`, which answers `GET /events`:

```typescript
const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

export default async (req, res) => {
    async function* generate() {
        for (let i = 0; i < 10; i++) {
            yield `data: ${JSON.stringify({ count: i, message: "tick" })}\n\n`;
            await sleep(1000);
        }
        yield `data: ${JSON.stringify({ done: true })}\n\n`;
    }

    return res.stream(generate());
};
```

Three things happen here:

1. `generate()` is an async generator. Each `yield` produces one SSE message.
2. `res.stream()` tells Tina4 to keep the connection open and send each chunk as the generator yields it.
3. The framework sets `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `Connection: keep-alive`, and `X-Accel-Buffering: no` for you.

`await sleep(1000)` doesn't block anything. Node keeps serving other requests while this generator waits. The `sleep` helper is one line, and the examples below repeat it in each file that needs it.

Start the server and test with curl:

```bash
curl -N http://localhost:7148/events
```

You see one message per second:

```
data: {"count":0,"message":"tick"}

data: {"count":1,"message":"tick"}

data: {"count":2,"message":"tick"}
```

Each message arrives the moment the server yields it. No buffering. No waiting for the full response.

---

## 4. The SSE Protocol

SSE messages are plain text with a simple format. Each message is one or more field lines followed by a blank line.

### The `data:` Field

The most common field. Contains the message payload.

```
data: Hello, world

```

Multiple `data:` lines in one message get joined with newlines:

```
data: line one
data: line two

```

The client receives this as `"line one\nline two"`.

### The `event:` Field

Names the event type. Without it, the browser fires `onmessage`. With it, the browser fires a named event listener.

```typescript
yield `event: metrics\ndata: ${JSON.stringify({ cpu: 42 })}\n\n`;
yield `event: alert\ndata: ${JSON.stringify({ level: "high", message: "CPU spike" })}\n\n`;
```

On the client:

```javascript
source.addEventListener("metrics", (e) => {
    const data = JSON.parse(e.data);
    updateDashboard(data);
});

source.addEventListener("alert", (e) => {
    const data = JSON.parse(e.data);
    showAlert(data.message);
});
```

Named events let you multiplex different data types on a single connection.

### The `id:` Field

Sets the last event ID. If the connection drops, the browser sends `Last-Event-ID` in the reconnection request. Your server can resume from where it left off.

```typescript
yield `id: ${i}\ndata: ${JSON.stringify({ count: i })}\n\n`;
```

### The `retry:` Field

Tells the browser how many milliseconds to wait before reconnecting after a disconnect.

```typescript
yield "retry: 5000\n\n"; // reconnect after 5 seconds
```

### The Delimiter

Every SSE message ends with two newlines: `\n\n`. This tells the browser that the message is complete. A single `\n` separates fields within one message.

```typescript
// One complete SSE message:
yield `event: update\nid: 42\ndata: ${JSON.stringify({ value: 100 })}\n\n`;

// Broken down:
// event: update\n        <- event type
// id: 42\n               <- event ID
// data: {"value":100}\n  <- payload
// \n                     <- end of message (blank line)
```

---

## 5. Frontend: EventSource

The browser provides `EventSource` for consuming SSE streams. It handles connection management, reconnection, and message parsing.

### Basic Usage

```javascript
const source = new EventSource("/events");

source.onmessage = function (event) {
    const data = JSON.parse(event.data);
    console.log("Received:", data);
};

source.onerror = function () {
    console.log("Connection lost. Reconnecting...");
};

source.onopen = function () {
    console.log("Connected");
};
```

`EventSource` reconnects automatically when the connection drops. The `onerror` handler fires, the browser waits (default 3 seconds), then reconnects. Your server receives a new request with the `Last-Event-ID` header if you sent event IDs.

### Named Events

```javascript
const source = new EventSource("/events");

source.addEventListener("metrics", function (event) {
    updateChart(JSON.parse(event.data));
});

source.addEventListener("notification", function (event) {
    showToast(JSON.parse(event.data));
});

source.addEventListener("heartbeat", function (event) {
    // Connection is alive
});
```

### Closing the Connection

```javascript
source.close();
```

The browser stops reconnecting. The server receives a client disconnect.

### With Authentication

`EventSource` does not support custom headers. Pass tokens as query parameters:

```javascript
const token = getAuthToken();
const source = new EventSource(`/events?token=${token}`);
```

On the server, in `src/routes/events/get.ts`:

```typescript
import { Auth } from "tina4-nodejs";

const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

export default async (req, res) => {
    const payload = Auth.validToken(req.query.token ?? "");
    if (!payload) {
        return res.status(401).json({ error: "Unauthorized" });
    }

    async function* generate() {
        while (true) {
            yield `data: ${JSON.stringify({ user: payload.email })}\n\n`;
            await sleep(5000);
        }
    }

    return res.stream(generate());
};
```

Query values arrive as strings on `req.query`. Check the token before you call `res.stream()`: once the stream starts, the status line has already gone out and you can't send a 401 any more.

---

## 6. Real Examples

### Live Dashboard

Stream database metrics every five seconds. Create `src/routes/events/dashboard/get.ts`:

```typescript
import { Database } from "tina4-nodejs/orm";

const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

export default async (req, res) => {
    const db = await Database.getConnection();

    async function* generate() {
        while (true) {
            const orders = await db.fetchOne("SELECT count(*) AS total FROM orders");
            const revenue = await db.fetchOne("SELECT sum(total) AS revenue FROM orders WHERE date(created_at) = date('now')");

            yield `data: ${JSON.stringify({ orders: orders.total, revenue: revenue.revenue ?? 0 })}\n\n`;
            await sleep(5000);
        }
    }

    return res.stream(generate());
};
```

`Database.getConnection()` is the connection from `TINA4_DATABASE_URL` (Chapter 5). The sum is `null` when there are no orders today, hence the `?? 0`.

The client updates the dashboard numbers without polling. One connection. One query every five seconds. No wasted requests.

### Build Progress

Stream deployment status as it happens. A folder in square brackets is a route parameter, so `src/routes/events/deploy/[buildId]/get.ts` answers `GET /events/deploy/{buildId}`:

```typescript
const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

export default async (req, res) => {
    const buildId = req.params.buildId;

    async function* generate() {
        const steps = [
            ["pull", "Pulling latest code..."],
            ["install", "Installing dependencies..."],
            ["test", "Running tests..."],
            ["build", "Building application..."],
            ["deploy", "Deploying to production..."],
            ["done", "Deployment complete"],
        ];

        for (const [step, message] of steps) {
            yield `event: progress\ndata: ${JSON.stringify({ step, message, build_id: buildId })}\n\n`;
            await sleep(2000); // simulate work
        }
    }

    return res.stream(generate());
};
```

The browser shows a progress bar that updates in real time. Each step arrives as it completes. The user watches the deployment unfold instead of staring at a spinner.

### LLM Chat Streaming

Stream AI responses token by token. This is how ChatGPT works.

The upstream API streams SSE too, so you're reading one stream and writing another. `Api.streamSse()` (the API client from Chapter 21) does the reading. It's an async generator of events, each with `data` and, when the upstream sends them, `event`, `id` and `retry`. Create `src/routes/events/chat/get.ts`:

```typescript
import { Api } from "tina4-nodejs";

export default async (req, res) => {
    const prompt = req.query.q ?? "Hello";
    const api = new Api("https://api.anthropic.com", {
        headers: {
            "x-api-key": process.env.ANTHROPIC_API_KEY ?? "",
            "anthropic-version": "2023-06-01",
        },
    });

    async function* generate() {
        // Call the LLM API with streaming enabled
        const events = api.streamSse("/v1/messages", {
            method: "POST",
            body: {
                model: "claude-sonnet-4-20250514",
                max_tokens: 512,
                stream: true,
                messages: [{ role: "user", content: prompt }],
            },
        });

        for await (const event of events) {
            if (event.event !== "content_block_delta") continue;

            const chunk = JSON.parse(event.data);
            yield `data: ${JSON.stringify({ token: chunk.delta?.text ?? "" })}\n\n`;
        }

        yield `data: ${JSON.stringify({ done: true })}\n\n`;
    }

    return res.stream(generate());
};
```

Each token goes out to the browser the moment the upstream sends it. If the upstream call fails part-way, Tina4 logs the error and ends your stream cleanly; the tokens already sent stay sent.

The frontend appends each token as it arrives:

```javascript
const source = new EventSource(`/events/chat?q=${encodeURIComponent(question)}`);
const output = document.getElementById("response");

source.onmessage = function (event) {
    const data = JSON.parse(event.data);
    if (data.done) {
        source.close();
        return;
    }
    output.textContent += data.token;
};
```

The response builds character by character. The user reads as the AI writes. No waiting for the full answer.

### File Processing Progress

Upload a CSV, stream the processing status. Create `src/routes/api/import/post.ts`:

```typescript
export default async (req, res) => {
    const upload = req.files?.csv;
    const file = Array.isArray(upload) ? upload[0] : upload;
    if (!file) {
        return res.status(400).json({ error: "No file" });
    }

    const lines = file.content.toString("utf-8").trim().split(/\r?\n/);
    const total = lines.length - 1; // minus header

    async function* generate() {
        for (let i = 1; i < lines.length; i++) {
            // Process each row
            const cols = lines[i].split(",");
            // ... insert into database ...
            yield `data: ${JSON.stringify({ processed: i, total, percent: Math.round((i / total) * 100) })}\n\n`;
        }

        yield `data: ${JSON.stringify({ done: true, total })}\n\n`;
    }

    return res.stream(generate(), "text/event-stream");
};
```

`file.content` is a `Buffer` holding the raw bytes of the upload. Splitting on `/\r?\n/` copes with a CSV saved on Windows too.

POST routes need a bearer token by default (Chapter 8), so send one with the upload:

```bash
curl -N -H "Authorization: Bearer $TOKEN" -F "csv=@products.csv" http://localhost:7148/api/import
```

The browser shows a progress bar that fills as each row is processed. The user sees exactly where the import stands.

---

## 7. Custom Content Types

SSE defaults to `text/event-stream`, but `res.stream()` accepts any content type as its second argument. Use this for newline-delimited JSON (NDJSON), chunked binary, or custom protocols.

### NDJSON Streaming

Create `src/routes/api/export/get.ts`:

```typescript
import { Database } from "tina4-nodejs/orm";

export default async (req, res) => {
    async function* generate() {
        const db = await Database.getConnection();
        const result = await db.fetch("SELECT * FROM products", [], 1000);
        for (const row of result.records) {
            yield JSON.stringify(row) + "\n";
        }
    }

    return res.stream(generate(), "application/x-ndjson");
};
```

Each line is a complete JSON object. The client reads line by line. No need to parse a giant array. The client's memory stays flat regardless of how many rows you export.

### Consuming NDJSON on the Client

```javascript
async function streamProducts() {
    const response = await fetch("/api/export");
    const reader = response.body.getReader();
    const decoder = new TextDecoder();
    let buffer = "";

    while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        buffer += decoder.decode(value, { stream: true });
        const lines = buffer.split("\n");
        buffer = lines.pop(); // keep incomplete line

        for (const line of lines) {
            if (line.trim()) {
                const product = JSON.parse(line);
                addToTable(product);
            }
        }
    }
}
```

---

## 8. SSE vs WebSocket

Both keep a persistent connection. Both push data in real time. The choice depends on the direction of communication.

| Use Case | Choose | Why |
|----------|--------|-----|
| Live dashboard | SSE | Server pushes metrics. Client only listens. |
| Chat application | WebSocket | Both sides send messages. |
| Notification feed | SSE | Server pushes. Client marks as read via separate HTTP POST. |
| Collaborative editor | WebSocket | Both sides send cursor positions and edits. |
| Build/deploy progress | SSE | Server streams status. Client watches. |
| LLM token streaming | SSE | Server streams tokens. Client displays them. |
| Online gaming | WebSocket | Low-latency, bi-directional input and state. |
| Stock ticker | SSE | Server pushes prices. Client displays. |
| File upload progress | HTTP (native) | Browser tracks upload. Server tracks processing via SSE. |

**Rule of thumb:** If the client only listens, use SSE. If the client sends data back on the same connection, use WebSocket.

SSE has one advantage WebSocket does not: automatic reconnection. The browser's `EventSource` reconnects without any code. WebSocket requires manual reconnection logic (or `frond.js` which handles it for you).

---

## 9. Production Considerations

### Nginx Proxy Buffering

Nginx buffers responses by default. SSE messages accumulate in the buffer and arrive in batches instead of one at a time. Tina4 sets `X-Accel-Buffering: no` on streaming responses, which tells Nginx to disable buffering for that response.

If you configure Nginx manually:

```nginx
location /events/ {
    proxy_pass http://localhost:7148;
    proxy_buffering off;
    proxy_cache off;
    proxy_set_header Connection '';
    proxy_http_version 1.1;
    chunked_transfer_encoding off;
}
```

### Connection Limits

Each SSE connection is a persistent HTTP connection. Most servers limit concurrent connections. Node serves them all from one event loop: an open stream costs a socket and a paused generator, not a thread, so one process holds a lot of idle streams. In production:

- Monitor open connections
- Set timeouts on long-running streams
- Close streams when the client no longer needs them

Create `src/routes/events/metrics/get.ts`:

```typescript
const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

export default async (req, res) => {
    async function* generate() {
        for (let i = 0; i < 3600; i++) { // max 1 hour (one message per second)
            yield `data: ${JSON.stringify({ cpu: getCpu() })}\n\n`;
            await sleep(1000);
        }
        yield `event: timeout\ndata: ${JSON.stringify({ message: "Stream expired. Reconnect." })}\n\n`;
    }

    return res.stream(generate());
};
```

`getCpu()` stands in for your own metric source.

When a client goes away, Tina4 notices at the generator's next `yield`, stops reading from it, and calls its `return()`. Any `finally` block in your generator runs, so that's the place to release what the stream holds.

### Heartbeat Messages

Some proxies and load balancers close idle connections after a timeout (typically 30-60 seconds). An SSE comment, a line that starts with `:`, keeps the connection alive. The browser ignores it.

Tina4 Node.js sends one for you. Every `text/event-stream` response gets a `: keep-alive` comment every 15 seconds, however quiet your generator is. Set `TINA4_SSE_HEARTBEAT` to a different number of seconds to change the interval, or to `0` to turn it off. Other content types never get it, so it can't end up inside an NDJSON export.

If you want the heartbeat to follow your own loop instead, write it yourself:

```typescript
async function* generate() {
    while (true) {
        if (hasNewData()) {
            yield `data: ${JSON.stringify(getData())}\n\n`;
        } else {
            yield ": heartbeat\n\n"; // SSE comment (colon prefix) - ignored by EventSource
        }
        await sleep(5000);
    }
}
```

Lines starting with `:` are SSE comments. The browser ignores them, but they keep the connection alive through proxies.

---

## 10. Exercise: Build a Live Metrics Dashboard

Build a dashboard that streams server metrics to the browser.

### Requirements

1. SSE endpoint at `GET /events/server-metrics` that streams every 3 seconds:
   - Current timestamp
   - A random CPU percentage (simulate with a small `randomInt(10, 90)` helper)
   - A random memory percentage
   - A random request count

2. HTML page at `GET /dashboard` that:
   - Connects to the SSE endpoint
   - Displays the four metrics in cards
   - Updates the values in real time (no page refresh)
   - Shows a "Connected" / "Reconnecting..." status indicator

### Test by:

1. Open `http://localhost:7148/dashboard`
2. Watch the numbers update every 3 seconds
3. Stop the server and verify "Reconnecting..." appears
4. Restart the server and verify it reconnects and resumes updating

---

## 11. Solution

Create `src/routes/events/server-metrics/get.ts`:

```typescript
const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));
const randomInt = (min: number, max: number) => min + Math.floor(Math.random() * (max - min + 1));

export default async (req, res) => {
    async function* generate() {
        yield "retry: 3000\n\n";
        let counter = 0;
        while (true) {
            const payload = JSON.stringify({
                timestamp: new Date().toISOString(),
                cpu: randomInt(10, 90),
                memory: randomInt(30, 85),
                requests: randomInt(100, 5000),
            });
            yield `id: ${counter}\ndata: ${payload}\n\n`;
            counter++;
            await sleep(3000);
        }
    }

    return res.stream(generate());
};
```

Create `src/routes/dashboard/get.ts`:

```typescript
export default async (req, res) => {
    const nonce = res.cspNonce;
    const html = `
    <!DOCTYPE html>
    <html>
    <head>
        <title>Live Dashboard</title>
        <style nonce="${nonce}">
            body { font-family: system-ui; max-width: 600px; margin: 40px auto; padding: 0 20px; }
            #status { color: #888; }
            #status.up { color: #22c55e; }
            #status.down { color: #ef4444; }
            .cards { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-top: 20px; }
            .card { background: #f5f5f5; padding: 20px; border-radius: 8px; }
            .label { color: #888; font-size: 14px; }
            .value { font-size: 32px; font-weight: 700; }
            .value.small { font-size: 16px; font-weight: 500; }
        </style>
    </head>
    <body>
        <h1>Server Metrics</h1>
        <p id="status">Connecting...</p>
        <div class="cards">
            <div class="card">
                <div class="label">CPU</div>
                <div id="cpu" class="value">--</div>
            </div>
            <div class="card">
                <div class="label">Memory</div>
                <div id="memory" class="value">--</div>
            </div>
            <div class="card">
                <div class="label">Requests/min</div>
                <div id="requests" class="value">--</div>
            </div>
            <div class="card">
                <div class="label">Last Update</div>
                <div id="time" class="value small">--</div>
            </div>
        </div>
        <script nonce="${nonce}">
            const source = new EventSource("/events/server-metrics");
            const status = document.getElementById("status");

            source.onopen = function () {
                status.textContent = "Connected";
                status.className = "up";
            };

            source.onmessage = function (event) {
                const data = JSON.parse(event.data);
                document.getElementById("cpu").textContent = data.cpu + "%";
                document.getElementById("memory").textContent = data.memory + "%";
                document.getElementById("requests").textContent = data.requests.toLocaleString();
                document.getElementById("time").textContent = new Date(data.timestamp).toLocaleTimeString();
            };

            source.onerror = function () {
                status.textContent = "Reconnecting...";
                status.className = "down";
            };
        </script>
    </body>
    </html>
    `;
    return res.html(html);
};
```

Note the `nonce` on the `<style>` and `<script>` tags. Tina4 sends a Content Security Policy (CSP) header on every response, and by default it only lets inline styles and scripts run when they carry that response's nonce. `res.cspNonce` gives you the value. Leave it out and the browser blocks the script, so the cards sit on `--` forever. The same policy blocks `style="..."` attributes, which is why the styling lives in the `<style>` block as classes.

Open `http://localhost:7148/dashboard`. The numbers update every three seconds. Stop the server. The status turns red: "Reconnecting..." Start it again. The status turns green. The numbers resume.

No polling. No WebSocket. No JavaScript timers. The browser handles everything.

---

## 12. What You Learned

- **SSE streams data from server to client** over a single HTTP connection. No upgrade. No special protocol.
- **`res.stream(generator)`** takes an async generator, keeps the connection open, and sends each chunk as the generator yields it.
- **The SSE protocol** uses `data:`, `event:`, `id:`, and `retry:` fields. Messages end with `\n\n`.
- **`EventSource`** on the client handles connection, parsing, and automatic reconnection.
- **Named events** let you multiplex different data types on one stream.
- **Custom content types** let you stream NDJSON, binary, or any format: pass the type as the second argument to `stream()`.
- **`Api.streamSse()`** reads an upstream SSE stream, such as an LLM API, one event at a time.
- **SSE is for one-way server pushes.** Use WebSocket when the client needs to send data back on the same connection.
- **Heartbeat comments** keep connections alive through proxies, and Tina4 sends `: keep-alive` every 15 seconds on its own (`TINA4_SSE_HEARTBEAT`). It also sets `X-Accel-Buffering: no` to disable nginx buffering, and stops your generator when the client goes away.

One direction. One connection. Real-time data. The server speaks. The client listens. The rest is infrastructure.
