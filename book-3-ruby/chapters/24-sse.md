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

Create `src/routes/events.rb`:

```ruby
Tina4::Router.get("/events") do |request, response|
  response.stream do |out|
    10.times do |i|
      out << "data: #{JSON.generate({ count: i, message: "tick" })}\n\n"
      sleep 1
    end
    out << "data: #{JSON.generate({ done: true })}\n\n"
  end
end
```

Three things happen here:

1. `response.stream` hands your block an output object, `out`. Each `out << "..."` sends one SSE message.
2. `response.stream` tells Tina4 to keep the connection open and write each chunk the moment you push it.
3. The framework sets `Content-Type: text/event-stream`, `Cache-Control: no-cache`, and `X-Accel-Buffering: no` for you.

Ruby has no async generators, and you don't need them here. Tina4's built-in server gives every connection its own thread, so `sleep 1` pauses this stream and nothing else.

If you'd rather build the source first and hand it over, `response.stream` also takes anything that responds to `each`, such as an `Enumerator`:

```ruby
Tina4::Router.get("/events/ticks") do |request, response|
  ticks = Enumerator.new do |out|
    3.times do |i|
      out << "data: #{JSON.generate({ count: i })}\n\n"
      sleep 1
    end
  end

  response.stream(ticks)
end
```

Both forms behave the same way. The rest of this chapter uses the block form.

Start the server and test with curl:

```bash
curl -N http://localhost:7147/events
```

You see one message per second:

```
data: {"count":0,"message":"tick"}

data: {"count":1,"message":"tick"}

data: {"count":2,"message":"tick"}
```

Each message arrives the moment the server writes it. No buffering. No waiting for the full response.

Add `-i` to see the headers. The built-in server can't know how long a stream will run, so it sends no `Content-Length` and ends the response by closing the connection. That's why you see `connection: close`. It's expected, and `EventSource` copes with it.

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

```ruby
out << "event: metrics\ndata: #{JSON.generate({ cpu: 42 })}\n\n"
out << "event: alert\ndata: #{JSON.generate({ level: "high", message: "CPU spike" })}\n\n"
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

```ruby
out << "id: #{i}\ndata: #{JSON.generate({ count: i })}\n\n"
```

### The `retry:` Field

Tells the browser how many milliseconds to wait before reconnecting after a disconnect.

```ruby
out << "retry: 5000\n\n" # reconnect after 5 seconds
```

### The Delimiter

Every SSE message ends with two newlines: `\n\n`. This tells the browser that the message is complete. A single `\n` separates fields within one message.

```ruby
# One complete SSE message:
out << "event: update\nid: 42\ndata: #{JSON.generate({ value: 100 })}\n\n"

# Broken down:
# event: update\n        <- event type
# id: 42\n               <- event ID
# data: {"value":100}\n  <- payload
# \n                     <- end of message (blank line)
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

On the server:

```ruby
Tina4::Router.get("/events") do |request, response|
  payload = Tina4::Auth.valid_token(request.query["token"].to_s)
  next response.json({ error: "Unauthorized" }, 401) unless payload

  response.stream do |out|
    loop do
      out << "data: #{JSON.generate({ user: payload["email"] })}\n\n"
      sleep 5
    end
  end
end
```

`request.query` is a plain Ruby `Hash` with string keys, so read the token with `request.query["token"]`. A missing token gives `nil`, and `.to_s` turns that into an empty string, which `valid_token` rejects. Check the token before you call `response.stream`: once the stream starts, the status line has already gone out and you can't send a 401 any more.

---

## 6. Real Examples

### Live Dashboard

Stream database metrics every five seconds:

```ruby
Tina4::Router.get("/events/dashboard") do |request, response|
  response.stream do |out|
    db = Tina4.database
    loop do
      orders = db.fetch_one("SELECT count(*) AS total FROM orders")
      revenue = db.fetch_one("SELECT sum(total) AS revenue FROM orders WHERE date(created_at) = date('now')")

      out << "data: #{JSON.generate({ orders: orders[:total], revenue: revenue[:revenue] || 0 })}\n\n"
      sleep 5
    end
  end
end
```

`Tina4.database` is the connection from `TINA4_DATABASE_URL` (Chapter 5). `fetch_one` returns a row with symbol keys, so read the columns as `orders[:total]` and `revenue[:revenue]`. The sum is `nil` when there are no orders today, hence the `|| 0`.

The client updates the dashboard numbers without polling. One connection. One query every five seconds. No wasted requests.

### Build Progress

Stream deployment status as it happens:

```ruby
Tina4::Router.get("/events/deploy/{build_id}") do |request, response|
  build_id = request.params[:build_id]
  steps = [
    ["pull", "Pulling latest code..."],
    ["install", "Installing dependencies..."],
    ["test", "Running tests..."],
    ["build", "Building application..."],
    ["deploy", "Deploying to production..."],
    ["done", "Deployment complete"]
  ]

  response.stream do |out|
    steps.each do |step, message|
      out << "event: progress\ndata: #{JSON.generate({ step: step, message: message, build_id: build_id })}\n\n"
      sleep 2 # simulate work
    end
  end
end
```

The browser shows a progress bar that updates in real time. Each step arrives as it completes. The user watches the deployment unfold instead of staring at a spinner.

### LLM Chat Streaming

Stream AI responses token by token. This is how ChatGPT works.

The upstream API streams SSE too, so you're reading one stream and writing another. `Tina4::API#stream_sse` (the API client from Chapter 21) does the reading. It parses the upstream body into events, each a Hash with `:data` and, when the upstream sends them, `:event`, `:id` and `:retry`:

```ruby
Tina4::Router.get("/events/chat") do |request, response|
  prompt = request.query["q"] || "Hello"
  api = Tina4::API.new("https://api.anthropic.com", headers: {
    "x-api-key" => ENV.fetch("ANTHROPIC_API_KEY"),
    "anthropic-version" => "2023-06-01"
  })

  response.stream do |out|
    # Call the LLM API with streaming enabled
    api.stream_sse("/v1/messages", method: "POST", body: {
      model: "claude-sonnet-4-20250514",
      max_tokens: 512,
      stream: true,
      messages: [{ role: "user", content: prompt }]
    }) do |event|
      next unless event[:event] == "content_block_delta"

      text = JSON.parse(event[:data]).dig("delta", "text").to_s
      out << "data: #{JSON.generate({ token: text })}\n\n"
    end

    out << "data: #{JSON.generate({ done: true })}\n\n"
  end
end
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

Upload a CSV, stream the processing status:

```ruby
Tina4::Router.post("/api/import") do |request, response|
  file = request.files["csv"]
  next response.json({ error: "No file" }, 400) unless file

  lines = file["content"].to_s.strip.lines(chomp: true)
  total = lines.length - 1 # minus header

  response.stream(content_type: "text/event-stream") do |out|
    lines.drop(1).each_with_index do |line, index|
      # Process each row
      cols = line.split(",")
      # ... insert into database ...
      processed = index + 1
      out << "data: #{JSON.generate({ processed: processed, total: total, percent: (processed * 100.0 / total).round })}\n\n"
    end

    out << "data: #{JSON.generate({ done: true, total: total })}\n\n"
  end
end
```

`file["content"]` holds the raw bytes of the upload. `lines(chomp: true)` splits on both `\n` and `\r\n`, so a CSV saved on Windows works too.

POST routes need a bearer token by default (Chapter 8), so send one with the upload:

```bash
curl -N -H "Authorization: Bearer $TOKEN" -F "csv=@products.csv" http://localhost:7147/api/import
```

The browser shows a progress bar that fills as each row is processed. The user sees exactly where the import stands.

---

## 7. Custom Content Types

SSE defaults to `text/event-stream`, but `response.stream` accepts any content type through its `content_type:` keyword. Use this for newline-delimited JSON (NDJSON), chunked binary, or custom protocols.

### NDJSON Streaming

```ruby
Tina4::Router.get("/api/export") do |request, response|
  response.stream(content_type: "application/x-ndjson") do |out|
    db = Tina4.database
    db.fetch("SELECT * FROM products", limit: 1000).each do |row|
      out << "#{JSON.generate(row)}\n"
    end
  end
end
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
    proxy_pass http://localhost:7147;
    proxy_buffering off;
    proxy_cache off;
    proxy_set_header Connection '';
    proxy_http_version 1.1;
    chunked_transfer_encoding off;
}
```

### Connection Limits

Each SSE connection is a persistent HTTP connection. Most servers limit concurrent connections. Tina4's built-in Ruby server runs one thread per connection, up to 1,024 at once; past that, it waits for a slot to free up before it accepts the next one. An open stream holds its thread for as long as it runs. In production:

- Monitor open connections
- Set timeouts on long-running streams
- Close streams when the client no longer needs them

```ruby
Tina4::Router.get("/events/metrics") do |request, response|
  response.stream do |out|
    3600.times do # max 1 hour (one message per second)
      out << "data: #{JSON.generate({ cpu: get_cpu })}\n\n"
      sleep 1
    end
    out << "event: timeout\ndata: #{JSON.generate({ message: "Stream expired. Reconnect." })}\n\n"
  end
end
```

`get_cpu` stands in for your own metric source.

When a client goes away, the next write fails. Tina4 catches that, stops running your block, and frees the thread. A stream that writes every second notices a dropped client within a second; one that sleeps for a minute between writes holds its thread for up to a minute. The log records it as `SSE/stream source error: Tina4::HttpServer::ClientGone`. Despite the wording, that's a client leaving, not a fault in your code.

### Heartbeat Messages

Some proxies and load balancers close idle connections after a timeout (typically 30-60 seconds). Send a heartbeat comment to keep the connection alive:

```ruby
response.stream do |out|
  loop do
    if has_new_data?
      out << "data: #{JSON.generate(get_data)}\n\n"
    else
      out << ": heartbeat\n\n" # SSE comment (colon prefix) - ignored by EventSource
    end
    sleep 5
  end
end
```

Lines starting with `:` are SSE comments. The browser ignores them, but they keep the connection alive through proxies. Tina4 Ruby doesn't send heartbeats for you, so write them yourself as above. A heartbeat also helps with dropped clients: it's a write, so a quiet stream still notices within one heartbeat that its client has gone.

---

## 10. Exercise: Build a Live Metrics Dashboard

Build a dashboard that streams server metrics to the browser.

### Requirements

1. SSE endpoint at `GET /events/server-metrics` that streams every 3 seconds:
   - Current timestamp
   - A random CPU percentage (simulate with `rand(10..90)`)
   - A random memory percentage
   - A random request count

2. HTML page at `GET /dashboard` that:
   - Connects to the SSE endpoint
   - Displays the four metrics in cards
   - Updates the values in real time (no page refresh)
   - Shows a "Connected" / "Reconnecting..." status indicator

### Test by:

1. Open `http://localhost:7147/dashboard`
2. Watch the numbers update every 3 seconds
3. Stop the server and verify "Reconnecting..." appears
4. Restart the server and verify it reconnects and resumes updating

---

## 11. Solution

Create `src/routes/server_metrics.rb`:

```ruby
require "time"

Tina4::Router.get("/events/server-metrics") do |request, response|
  response.stream do |out|
    out << "retry: 3000\n\n"
    counter = 0
    loop do
      payload = JSON.generate({
        timestamp: Time.now.utc.iso8601,
        cpu: rand(10..90),
        memory: rand(30..85),
        requests: rand(100..5000)
      })
      out << "id: #{counter}\ndata: #{payload}\n\n"
      counter += 1
      sleep 3
    end
  end
end

Tina4::Router.get("/dashboard") do |request, response|
  nonce = response.csp_nonce
  html = <<~HTML
    <!DOCTYPE html>
    <html>
    <head>
        <title>Live Dashboard</title>
        <style nonce="#{nonce}">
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
        <script nonce="#{nonce}">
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
  HTML
  response.html(html)
end
```

Note the `nonce` on the `<style>` and `<script>` tags. Tina4 sends a Content Security Policy (CSP) header on every response, and by default it only lets inline styles and scripts run when they carry that response's nonce. `response.csp_nonce` gives you the value. Leave it out and the browser blocks the script, so the cards sit on `--` forever. The same policy blocks `style="..."` attributes, which is why the styling lives in the `<style>` block as classes.

Open `http://localhost:7147/dashboard`. The numbers update every three seconds. Stop the server. The status turns red: "Reconnecting..." Start it again. The status turns green. The numbers resume.

No polling. No WebSocket. No JavaScript timers. The browser handles everything.

---

## 12. What You Learned

- **SSE streams data from server to client** over a single HTTP connection. No upgrade. No special protocol.
- **`response.stream { |out| ... }`** keeps the connection open and writes each chunk the moment you push it with `out <<`. It also takes an `Enumerator`, or anything with `each`.
- **The SSE protocol** uses `data:`, `event:`, `id:`, and `retry:` fields. Messages end with `\n\n`.
- **`EventSource`** on the client handles connection, parsing, and automatic reconnection.
- **Named events** let you multiplex different data types on one stream.
- **Custom content types** let you stream NDJSON, binary, or any format: pass `content_type:` to `stream`.
- **`Tina4::API#stream_sse`** reads an upstream SSE stream, such as an LLM API, one event at a time.
- **SSE is for one-way server pushes.** Use WebSocket when the client needs to send data back on the same connection.
- **Heartbeat comments** keep connections alive through proxies, and Tina4 Ruby leaves them to you. Tina4 sets `X-Accel-Buffering: no` to disable nginx buffering, and stops your block when a write finds the client gone.

One direction. One connection. Real-time data. The server speaks. The client listens. The rest is infrastructure.
