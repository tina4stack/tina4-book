# Chapter 26: Dependency Injection Container

## 1. The Problem With Hard Dependencies

Your route handler creates a `Tina4::Database` instance directly. Your mailer instantiates its SMTP connection inline. Your PDF generator calls `Tina4::API.new(...)` inside the method body.

Hard dependencies make code hard to test (you cannot point the route at a throwaway database), hard to reconfigure (the connection string is buried in 12 files), and hard to share (every caller creates its own instance instead of sharing one).

A DI container is a registry. You register services by name once. Everything that needs a service asks the container for it by name. Production registers the real database, mail server and payment provider. Tests register real ones that are cheap to run: an in-memory database, a mail server on your machine, the payment provider's sandbox.

---

## 2. Registering a Service

```ruby
Tina4::Container.singleton(:database) do
  Tina4::Database.new(ENV["TINA4_DATABASE_URL"])
end
```

The block is a factory. `singleton` runs it the first time the service is asked for (lazy initialization), keeps the result, and hands back that same instance on every later call.

`Tina4::Container` has three ways to register:

| Call | What `get` returns |
|------|--------------------|
| `register(:name, object)` | That object, every time |
| `register(:name) { ... }` | A fresh result of the block, on every call |
| `singleton(:name) { ... }` | The block's first result, built once on first use |

Use `singleton` for anything you want to share, such as a database connection or an HTTP client. Use `register` with a block when every caller needs its own instance. Register your services once at startup, in `app.rb` before `Tina4.run!`, so they are in place before the first request.

### Registering Multiple Services

```ruby
Tina4::Container.singleton(:database) do
  Tina4::Database.new(ENV["TINA4_DATABASE_URL"])
end

Tina4::Container.singleton(:cache) do
  Tina4::QueryCache.new(default_ttl: 60, max_size: 1000)
end

Tina4::Container.singleton(:stripe) do
  Tina4::API.new("https://api.stripe.com", headers: {
    "Authorization"  => "Bearer #{ENV['STRIPE_SECRET_KEY']}",
    "Content-Type"   => "application/json",
    "Stripe-Version" => "2024-11-20"
  })
end

Tina4::Container.singleton(:mailer) do
  Tina4::Messenger.new(
    host:     ENV["TINA4_MAIL_HOST"],
    port:     ENV["TINA4_MAIL_PORT"].to_i,
    username: ENV["TINA4_MAIL_USERNAME"],
    password: ENV["TINA4_MAIL_PASSWORD"]
  )
end
```

---

## 3. Getting a Service

```ruby
db = Tina4::Container.get(:database)
users = db.fetch("SELECT * FROM users")
```

The first `get` on a singleton runs the factory block. Every later call returns the same instance. Asking for a name that was never registered raises `KeyError`.

---

## 4. Checking Registration

```ruby
if Tina4::Container.has?(:cache)
  cache = Tina4::Container.get(:cache)
  cached = cache.get("products:list")
end
```

---

## 5. Using Services in Route Handlers

```ruby
Tina4::Router.get("/api/users") do |request, response|
  db = Tina4::Container.get(:database)

  users = db.fetch("SELECT id, name, email FROM users")

  response.json({ users: users, count: users.count })
end

Tina4::Router.post("/api/orders") do |request, response|
  body   = request.body
  db     = Tina4::Container.get(:database)
  mailer = Tina4::Container.get(:mailer)
  stripe = Tina4::Container.get(:stripe)

  result = stripe.post("/v1/payment_intents", body: {
    amount:   (body["total"].to_f * 100).to_i,
    currency: "usd"
  })

  unless result.success?
    next response.json({ error: "Payment failed" }, 402)
  end

  db.execute(
    "INSERT INTO orders (email, total, payment_intent) VALUES (?, ?, ?)",
    [body["email"], body["total"], result.json["id"]]
  )
  order_id = db.get_last_id

  mailer.send(
    to:      body["email"],
    subject: "Order Confirmation",
    body:    "Your order ##{order_id} has been placed."
  )

  response.json({ order_id: order_id }, 201)
end
```

`execute` returns `true`, not the new row's id. Read the id with `db.get_last_id` straight after the insert. The API client's `result.body` is the raw response text; `result.json` parses it.

---

## 6. reset: Reset the Container

Remove all registered services and their cached instances.

```ruby
Tina4::Container.reset
```

Use `reset` in tests to start fresh between test cases, then register the services that test needs.

---

## 7. Testing With the Container

A test needs the same services as production, but cheap ones it can throw away. Because every route asks the container, a test swaps a registration for a real alternative and the route never notices:

| Service | Production | Test |
|---------|------------|------|
| `:database` | Your app database | An in-memory SQLite database, new for every test |
| `:mailer` | Your mail provider | A mail server on your machine, such as GreenMail |
| `:stripe` | `https://api.stripe.com` | The provider's sandbox |

Nothing here is a fake. The in-memory database runs real SQL. The local mail server receives real email. The sandbox answers real HTTP requests.

Stripe's test mode is a sandbox. So is a small Tina4 app on your machine that answers the one call your code makes. Create one with `tina4 init ruby payments-sandbox` and give it this route:

```ruby
# payments-sandbox/src/routes/payment_intents.rb
Tina4::Router.post("/v1/payment_intents") do |request, response|
  response.json({ id: "pi_test_#{Time.now.to_i}", amount: request.body["amount"], status: "succeeded" })
end.no_auth
```

Start it with `tina4 serve --port 7200`. Then the test registers the real services:

```ruby
# test/test_orders.rb
require "minitest/autorun"
require "tina4ruby"

Tina4.initialize!(Dir.pwd)  # load .env and discover src/routes, as the server does

class OrderTest < Minitest::Test
  SANDBOX = ENV.fetch("PAYMENTS_SANDBOX", "127.0.0.1:7200")
  SMTP_HOST = "127.0.0.1"

  def setup
    Tina4::Container.reset

    db = Tina4::Database.new("sqlite::memory:")
    db.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY AUTOINCREMENT, email TEXT, total REAL, payment_intent TEXT)")
    Tina4::Container.register(:database, db)

    Tina4::Container.register(:mailer,
      Tina4::Messenger.new(host: SMTP_HOST, port: 4025, encryption: "none", from_address: "shop@example.test"))

    Tina4::Container.register(:stripe,
      Tina4::API.new("http://#{SANDBOX}", allow_hosts: [SANDBOX]))
  end

  def teardown
    Tina4::Container.reset
  end

  def test_order_is_charged_saved_and_confirmed
    email = "buyer-#{Time.now.to_i}@example.test"
    token = Tina4::Auth.get_token({ "user_id" => 1 })
    result = Tina4::TestClient.new.post("/api/orders",
      json: { email: email, total: 19.99 },
      headers: { "Authorization" => "Bearer #{token}" })

    assert_equal 201, result.status

    order = Tina4::Container.get(:database).fetch_one("SELECT * FROM orders WHERE id = ?", [result.json["order_id"]])
    assert_equal email, order[:email]
    assert order[:payment_intent].start_with?("pi_test_")

    inbox = Tina4::Messenger.new(imap_host: SMTP_HOST, imap_port: 4143, imap_encryption: "none",
                                 imap_username: email, imap_password: email).inbox
    assert_equal ["Order Confirmation"], inbox.map { |message| message[:subject] }
  end
end
```

Run it from the project root with `ruby test/test_orders.rb`, with the sandbox and the mail server running. `Tina4.initialize!` loads `.env` and your route files the way the server does at boot. `POST` routes need a bearer token, so the test signs one with `Tina4::Auth.get_token`, which reads `TINA4_SECRET` from that `.env`.

Each registration points at something real and local:

- `sqlite::memory:` is a full SQLite database that lives only as long as the connection. Every test gets an empty one, so tests cannot see each other's rows.
- GreenMail accepts mail for any address and opens a mailbox for it, with the address as both login and password. The test reads that mailbox over IMAP to prove the email went out.
- `Tina4::API` refuses private addresses such as `127.0.0.1` by default, a guard against server-side request forgery. `allow_hosts:` opens exactly the sandbox's host and port, so the guard stays on for everything else.

The route code is the same in production and in the test. The container is the only seam.

---

## 8. Service Dependencies

A factory block can get other services from the container.

```ruby
Tina4::Container.singleton(:order_service) do
  db     = Tina4::Container.get(:database)
  mailer = Tina4::Container.get(:mailer)
  stripe = Tina4::Container.get(:stripe)

  OrderService.new(db: db, mailer: mailer, stripe: stripe)
end
```

```ruby
class OrderService
  def initialize(db:, mailer:, stripe:)
    @db     = db
    @mailer = mailer
    @stripe = stripe
  end

  def place(email:, total:)
    result = @stripe.post("/v1/payment_intents", body: {
      amount: (total * 100).to_i, currency: "usd"
    })

    raise "Payment failed" unless result.success?

    @db.execute("INSERT INTO orders (email, total) VALUES (?, ?)", [email, total])
    order_id = @db.get_last_id

    @mailer.send(to: email, subject: "Order ##{order_id} confirmed", body: "Thank you for your order.")

    order_id
  end
end
```

```ruby
Tina4::Router.post("/api/orders") do |request, response|
  body    = request.body
  service = Tina4::Container.get(:order_service)

  order_id = service.place(email: body["email"], total: body["total"].to_f)
  response.json({ order_id: order_id }, 201)
rescue => e
  response.json({ error: e.message }, 500)
end
```

The route handler has one job: parse the request, delegate to the service, return the response.

---

## 9. Gotchas

### 1. reset drops cached instances

`reset` removes every registration and every cached singleton. Any `get` after `reset` raises `KeyError` until you register the service again.

### 2. register with a block builds a new instance every time

`register(:name) { ... }` runs the block on every `get`, so two callers never share the result. When a service must be shared, such as a connection pool, register it with `singleton`. A shared instance is used from every request thread, so if it is not thread-safe, guard it with a mutex.

### 3. Circular dependencies blow the stack

If service A gets B, and B gets A during factory execution, each factory calls the other until Ruby raises `SystemStackError`. Restructure to break the cycle.

### 4. Registration order does not matter

A factory block that gets `:database` runs when its own service is first asked for, not when it is registered. Registration order does not matter. The order you ask for services in does.
