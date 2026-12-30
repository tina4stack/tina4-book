# Chapter 27: Service Runner

## 1. Work That Runs Forever

Some work does not fit inside an HTTP request. A heartbeat that pings a health check endpoint every 30 seconds. A queue consumer that processes jobs continuously.

These are background services: long-running work that starts with the app and runs until it stops.

Tina4's Service Runner manages background services. Register a service with a name, a schedule, and a block. The runner starts it in a background thread and calls your block on that schedule. It hands every call a `ServiceContext`, and `ctx.running` turns `false` when the service is asked to stop.

---

## 2. Defining a Service

```ruby
Tina4.service("heartbeat", interval: 30) do |ctx|
  Tina4::Log.info("Heartbeat", status: "alive", time: Time.now.utc.iso8601)
end
```

The runner calls the block straight away, then every 30 seconds, in a background thread. You write no loop and no `sleep`.

The option you pass picks the schedule:

| Option | What the runner does |
|--------|----------------------|
| `interval: 30` | Calls the block, waits 30 seconds, calls it again |
| `timing: "0 8 * * *"` | Calls the block when the cron expression matches (here, 08:00 every day) |
| `daemon: true` | Calls the block once and lets it run its own loop: `while ctx.running` |
| none | Calls the block once |

`Tina4.service` passes the options through to `Tina4::ServiceRunner.register`, which takes them as its third argument: `Tina4::ServiceRunner.register("heartbeat", nil, interval: 30) { |ctx| ... }`.

---

## 3. Starting All Services

```ruby
Tina4::ServiceRunner.start
```

Called with no argument, `start` launches every registered service in its own background thread. Call it once, in `app.rb`. Put your services in `src/services/` and let the runner load them:

```ruby
# app.rb
require "tina4ruby"

Tina4.initialize!(__dir__)          # .env, database, routes
Tina4::ServiceRunner.discover       # loads every .rb file in src/services/
Tina4::ServiceRunner.start
Tina4.on_shutdown { Tina4::ServiceRunner.stop }

Tina4.run!(__dir__)
```

`Tina4.initialize!` runs first so the database is connected before the first service runs. `Tina4.run!` sees the app is already initialized and goes straight to serving. The `on_shutdown` line is covered in section 12.

---

## 4. Starting a Single Service

```ruby
Tina4::ServiceRunner.start("heartbeat")
```

Useful for starting services conditionally based on environment or configuration.

---

## 5. Stopping Services

```ruby
# Stop a specific service
Tina4::ServiceRunner.stop("heartbeat")

# Stop all running services (no argument)
Tina4::ServiceRunner.stop
```

`stop` sets `ctx.running` to `false` and waits up to 5 seconds for the service's thread to finish. An `interval:` or `timing:` service stops at its next check. A `daemon:` service stops when its own loop next looks at `ctx.running`. A block that never looks at `ctx.running`, such as a bare `loop do`, cannot be stopped this way: `stop` gives up after 5 seconds and the thread keeps running.

---

## 6. Checking Service Status

```ruby
Tina4::ServiceRunner.is_running("heartbeat")
# => true or false

Tina4::ServiceRunner.list
# => [
#      { name: "heartbeat", options: { interval: 30 }, running: true,  last_run: <Time>, error_count: 0 },
#      { name: "metrics_collector", options: { interval: 60 }, running: false, last_run: nil, error_count: 0 }
#    ]
```

---

## 7. What Happens When a Service Fails

When the block raises, the runner logs the error and adds one to `error_count`. What happens next depends on the schedule:

- `interval:` and `timing:` services keep going. The next call runs on schedule. After `max_retries` failures in a row (default 3) plus one more, the service stops.
- A `daemon:` service is called again after one second, up to `max_retries` more times.
- A service with no schedule runs once and is not restarted.

```ruby
Tina4.service("payment_sync", interval: 10, max_retries: 5) do |ctx|
  sync_payments
rescue => e
  Tina4::Log.error("Service error", service: "payment_sync", error: e.message)
  raise  # re-raise so the runner counts the failure
end
```

A success resets the count, so `max_retries: 5` lets the sync fail five times in a row and keep running. One more failure in that run stops it, and `list` shows `running: false`.

---

## 8. Queue Consumer Service

The most common background service: processing a queue continuously.

```ruby
Tina4.service("email_consumer", daemon: true) do |ctx|
  queue = Tina4::Queue.new(topic: "emails")
  mail = Tina4::Messenger.new

  while ctx.running
    job = queue.pop

    if job.nil?
      sleep 1  # No jobs -- wait before polling again
      next
    end

    payload = job.payload
    begin
      result = mail.send(to: payload["to"], subject: payload["subject"], body: payload["body"])
      raise result[:message] unless result[:success]
      job.complete

      Tina4::Log.info("Email sent", to: payload["to"], subject: payload["subject"])
    rescue => e
      job.fail(e.message)
      Tina4::Log.error("Email failed", to: payload["to"], error: e.message)
    end
  end
end
```

A payload comes back from the queue with string keys, so read `payload["to"]`, not `payload[:to]`. `mail.send` returns `{ success:, message:, id: }` rather than raising, so check `result[:success]` before you mark the job complete.

---

## 9. Scheduled Task Service

Run a task on a schedule with a cron expression.

```ruby
Tina4.service("daily_report", timing: "0 8 * * *") do |ctx|
  Tina4::Log.info("Generating daily report")

  db = Tina4.database
  row = db.fetch_one("SELECT COUNT(*) AS orders FROM orders WHERE DATE(created_at) = DATE('now')")

  Tina4::Log.info("Daily report complete", orders_today: row[:orders])
end
```

The runner checks the expression every 5 seconds (`TINA4_SERVICE_SLEEP`) and calls the block once in each matching minute.

---

## 10. Metrics Collector Service

```ruby
Tina4.service("metrics_collector", interval: 60) do |ctx|
  mem_mb = `ps -o rss= -p #{Process.pid}`.strip.to_i / 1024

  Tina4::Log.info("Metrics",
    memory_mb:  mem_mb,
    pid:        Process.pid,
    threads:    Thread.list.count
  )
end
```

`ps -o rss=` works on Linux and macOS.

---

## 11. Listing Registered Services

```ruby
Tina4::ServiceRunner.list.each do |info|
  puts "#{info[:name]}: #{info[:running] ? 'running' : 'stopped'}"
end
```

Output:

```
heartbeat: running
email_consumer: running
daily_report: running
metrics_collector: running
```

---

## 12. Shutdown Hooks

A service cleans up when it is stopped. In a `daemon:` service, the code after the `while ctx.running` loop is the shutdown hook: it runs once `stop` turns `ctx.running` off.

```ruby
Tina4.service("database_sync", daemon: true) do |ctx|
  while ctx.running
    sync_records(Tina4.database)
    sleep 1
  end

  Tina4::Log.info("Database sync shutting down -- finishing the last batch")
  sync_records(Tina4.database)
end
```

Keep the `sleep` inside the loop short. `stop` waits up to 5 seconds, so a service that sleeps longer can be cut off before it reaches its cleanup.

Tina4's own shutdown, on `SIGTERM` or `SIGINT`, drains requests and closes the database, but it does not stop your services. Register that in `app.rb`, as in section 3:

```ruby
Tina4.on_shutdown { Tina4::ServiceRunner.stop }
```

`on_shutdown` hooks run while the database is still open, so the cleanup above can still write.

---

## 13. Gotchas

### 1. Services share the main process

Background services run in threads, not separate processes. A runaway service that consumes 100% CPU affects the HTTP server running in the same process. Keep service work lightweight or move heavy computation to separate processes via the queue system.

### 2. A daemon loop needs a sleep

A `daemon:` service runs its own loop. A loop with no `sleep` spins the CPU at 100%. `interval:` and `timing:` services do the waiting for you.

### 3. Thread safety

Services share memory with the main thread. Access shared mutable state (global variables, class variables, shared caches) through a mutex.

```ruby
COUNTER_MUTEX = Mutex.new
COUNTER = { value: 0 }

Tina4.service("counter_service", interval: 1) do |ctx|
  COUNTER_MUTEX.synchronize { COUNTER[:value] += 1 }
end
```

### 4. stop on shutdown

Register `Tina4.on_shutdown { Tina4::ServiceRunner.stop }` instead of trapping `SIGTERM` yourself. `Tina4.run!` installs its own `SIGTERM` and `SIGINT` handlers, to drain requests and close the database, and they replace a `trap("SIGTERM")` you set earlier in `app.rb`. Your trap never runs, so your services are never stopped.
