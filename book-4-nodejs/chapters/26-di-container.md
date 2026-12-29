# Chapter 26: DI Container

## 1. Stop Passing Dependencies Through Every Function Call

Your database connection, email client, cache client, payment gateway, and logger are needed in dozens of places. You could import them all directly. You could pass them as function parameters. Both approaches make testing hard and create tight coupling.

Dependency injection (DI) separates what you need from how you get it. A container holds instances. You register once. You resolve anywhere. A test registers real services that are cheap to run, such as an in-memory database, without touching production code.

Tina4's `Container` class is a lightweight DI container. Register factories. Resolve by name. Singleton or transient. No reflection magic, no decorators.

---

## 2. The Container Class

```typescript
import { Container } from "tina4-nodejs";
```

`Container` is a class you instantiate. You can have multiple containers for different subsystems, or use a single application-wide container.

---

## 3. Registering a Service

`register()` stores a factory function under a name:

```typescript
import { Container, Messenger } from "tina4-nodejs";

const container = new Container();

// Register a factory function
container.register("mailer", () => new Messenger());

const mailer1 = container.get("mailer");
const mailer2 = container.get("mailer");
console.log(mailer1 === mailer2);  // false
```

Every call to `container.get("mailer")` invokes the factory and returns a new instance. The factory takes no arguments.

---

## 4. Singleton Registration

Use `singleton()` to register a service that is only instantiated once. Every call to `get()` returns the same instance:

```typescript
import { Container } from "tina4-nodejs";
import { Database } from "tina4-nodejs/orm";

const container = new Container();

// Database connections are expensive -- only create one
container.singleton("db", () => {
    return Database.getConnection();
});

// Both calls return the exact same connection object
const db1 = await container.get("db");
const db2 = await container.get("db");
console.log(db1 === db2);  // true
```

`Database.getConnection()` returns a promise, so the singleton caches that promise and every `get("db")` is awaited. With no argument it connects to `TINA4_DATABASE_URL`.

Use `singleton` for: database connections, cache clients, API clients, configuration objects. Use `register` (transient) for: request-scoped services, services with per-call state.

---

## 5. Resolving Services with get()

```typescript
import { Messenger } from "tina4-nodejs";

container.register("mailer", () => new Messenger());

const mailer = container.get<Messenger>("mailer");
await mailer.send("alice@example.com", "Welcome!", "Thanks for signing up.");
```

Provide a type parameter for TypeScript type safety. The container returns `unknown` without one; with a type parameter it returns the typed instance. Getting a name that was never registered throws `service not registered: <name>`.

---

## 6. Checking Registration with has()

```typescript
if (container.has("payment")) {
    const payment = container.get("payment");
    // ...
} else {
    console.warn("Payment service not registered");
}
```

`has()` returns `true` if a name is registered, regardless of whether the service has been instantiated yet.

---

## 7. Resetting the Container

Remove all registrations, useful in tests:

```typescript
container.reset();
```

After `reset()`, any call to `get()` throws until services are re-registered. To replace one service, register it again: `register()` and `singleton()` overwrite an existing name and drop its cached instance.

---

## 8. Services That Depend on Other Services

A factory can get other services from the container it is registered in:

```typescript
import { Container, Messenger } from "tina4-nodejs";

class NotificationService {
    constructor(private mailer: Messenger, private from: string) {}

    async notify(to: string, message: string) {
        return this.mailer.send(to, `Message from ${this.from}`, message);
    }
}

const container = new Container();

container.singleton("config", () => ({
    appName: process.env.APP_NAME ?? "My Store"
}));

container.singleton("mailer", () => new Messenger());

container.singleton("notifier", () => {
    const config = container.get<{ appName: string }>("config");
    return new NotificationService(container.get<Messenger>("mailer"), config.appName);
});

// All dependencies resolved automatically
const notifier = container.get<NotificationService>("notifier");
```

---

## 9. Application-Wide Container Pattern

Expose a single container instance from a module so it can be imported anywhere:

`src/container.ts`:

```typescript
import { Container, Messenger, Api } from "tina4-nodejs";
import { Database } from "tina4-nodejs/orm";

export class OrderService {
    constructor(private db: Promise<Database>, private payments: Api, private mailer: Messenger) {}

    async place(email: string, total: number) {
        const charge = await this.payments.post("/v1/payment_intents", { amount: Math.round(total * 100), currency: "usd" });
        if (charge.error || (charge.http_code !== 200 && charge.http_code !== 201)) {
            throw new Error("Payment failed");
        }

        const db = await this.db;
        await db.execute(
            "INSERT INTO orders (email, total, payment_intent) VALUES (?, ?, ?)",
            [email, total, (charge.body as { id: string }).id]
        );
        const orderId = db.getLastId();

        await this.mailer.send(email, "Order Confirmation", `Your order #${orderId} has been placed.`);
        return { orderId, total };
    }
}

export const app = new Container();

app.singleton("db", () => Database.getConnection());

app.singleton("payments", () => new Api(process.env.PAYMENTS_URL ?? "https://api.stripe.com", {
    bearerToken: process.env.STRIPE_SECRET_KEY ?? ""
}));

app.singleton("mailer", () => new Messenger());

app.register("orderService", () => new OrderService(
    app.get<Promise<Database>>("db"),
    app.get<Api>("payments"),
    app.get<Messenger>("mailer")
));
```

`src/routes/orders.ts`, imported in `app.ts` before `startServer()` (Chapter 2):

```typescript
import { Router } from "tina4-nodejs";
import { app, OrderService } from "../container";

Router.post("/api/orders", async (req, res) => {
    const orderService = app.get<OrderService>("orderService");
    try {
        const result = await orderService.place(req.body.email, Number(req.body.total));
        return res.status(201).json(result);
    } catch (err) {
        return res.status(402).json({ error: (err as Error).message });
    }
});
```

`orderService` is transient, so each request builds one from whatever `db`, `payments` and `mailer` are registered at that moment.

---

## 10. Testing with the DI Container

A test needs the same services as production, but cheap ones it can throw away. Because the route asks the container, a test swaps a registration for a real alternative and the route never notices:

| Service | Production | Test |
|---------|------------|------|
| `db` | Your app database | An in-memory SQLite database, new for every test |
| `mailer` | Your mail provider | A mail server on your machine, such as GreenMail |
| `payments` | `https://api.stripe.com` | The provider's sandbox |

Nothing here is a fake. The in-memory database runs real SQL. The local mail server receives real email. The sandbox answers real HTTP requests.

Stripe's test mode is a sandbox. So is a small Tina4 app on your machine that answers the one call your code makes. Create one with `tina4 init nodejs payments-sandbox` and give it this file-based route:

```typescript
// payments-sandbox/src/routes/v1/payment_intents/post.ts
export const noAuth = true;

export default async (req, res) => {
    return res.json({ id: `pi_test_${Date.now()}`, amount: req.body.amount, status: "succeeded" });
};
```

Start it with `tina4 serve --port 7200`. Then the test registers the real services:

```typescript
// tests/orders.test.ts
import { test, beforeEach, afterEach } from "node:test";
import assert from "node:assert/strict";
import { Api, Messenger, TestClient, getToken } from "tina4-nodejs";
import { Database } from "tina4-nodejs/orm";
import { app } from "../src/container";
import "../src/routes/orders";

const SANDBOX = process.env.PAYMENTS_SANDBOX ?? "127.0.0.1:7200";
const SMTP_HOST = "127.0.0.1";

beforeEach(() => {
    app.singleton("db", async () => {
        const db = await Database.getConnection("sqlite::memory:");
        await db.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY AUTOINCREMENT, email TEXT, total REAL, payment_intent TEXT)");
        return db;
    });
    app.singleton("mailer", () => new Messenger({ host: SMTP_HOST, port: 4025, encryption: "none", fromAddress: "shop@example.test" }));
    app.singleton("payments", () => new Api(`http://${SANDBOX}`, { allowHosts: [SANDBOX] }));
});

afterEach(() => {
    app.singleton("db", () => Database.getConnection());
});

test("an order is charged, saved and confirmed", async () => {
    const email = `buyer-${Date.now()}@example.test`;
    const client = new TestClient();
    const res = await client.post("/api/orders", {
        json: { email, total: 19.99 },
        headers: { Authorization: `Bearer ${getToken({ user_id: 1 })}` }
    });

    assert.equal(res.status, 201);

    const db = await app.get<Promise<Database>>("db");
    const order = await db.fetchOne<{ email: string; payment_intent: string }>(
        "SELECT * FROM orders WHERE id = ?", [res.json().orderId]);
    assert.equal(order?.email, email);
    assert.ok(order?.payment_intent.startsWith("pi_test_"));

    const inbox = await new Messenger({ imapHost: SMTP_HOST, imapPort: 4143, imapEncryption: "none",
                                        imapUser: email, imapPass: email }).inbox();
    assert.deepEqual(inbox.map(message => message.subject), ["Order Confirmation"]);
});
```

Run it with `npx tsx --test tests/orders.test.ts`, with the sandbox and the mail server running. Each registration points at something real and local:

- `sqlite::memory:` is a full SQLite database that lives only as long as the connection. Every test gets an empty one, so tests cannot see each other's rows.
- GreenMail accepts mail for any address and opens a mailbox for it, with the address as both login and password. The test reads that mailbox over IMAP to prove the email went out.
- `Api` refuses private addresses such as `127.0.0.1` by default, a guard against server-side request forgery. `allowHosts` opens exactly the sandbox's host and port, so the guard stays on for everything else.

The route handlers never change. The container is the only seam.

---

## 11. Exercise: Build a Service Container for a Store API

Wire together a product store API using the DI container.

### Requirements

1. Register three singletons: `productRepo` (in-memory data), `priceService` (computes discounts), and `logger` (structured logging)
2. Register a transient `productService` that depends on all three
3. Create a `GET /api/store/{id}` route that uses `productService` to fetch a product with its discounted price

### Test with:

```bash
curl http://localhost:7148/api/store/1
curl http://localhost:7148/api/store/99  # should return 404
```

---

## 12. Solution

`src/store/container.ts`:

```typescript
import { Container, Log } from "tina4-nodejs";

type Product = { id: number; name: string; basePrice: number; category: string };

const products: Product[] = [
    { id: 1, name: "Wireless Keyboard", basePrice: 79.99, category: "Electronics" },
    { id: 2, name: "Yoga Mat", basePrice: 29.99, category: "Fitness" },
    { id: 3, name: "Standing Desk", basePrice: 549.99, category: "Electronics" }
];

const discounts: Record<string, number> = { Electronics: 0.05, Fitness: 0.10 };

export const store = new Container();

// Repository: source of truth
store.singleton("productRepo", () => ({
    findById: (id: number) => products.find(p => p.id === id) ?? null
}));

// Price service: applies category discounts
store.singleton("priceService", () => ({
    calculate: (basePrice: number, category: string) => {
        const discount = discounts[category] ?? 0;
        return {
            original: basePrice,
            discount: parseFloat((basePrice * discount).toFixed(2)),
            final: parseFloat((basePrice * (1 - discount)).toFixed(2))
        };
    }
}));

// Logger singleton
store.singleton("logger", () => Log);

type ProductRepo = { findById: (id: number) => Product | null };
type PriceService = { calculate: (basePrice: number, category: string) => { original: number; discount: number; final: number } };

// Product service: transient, depends on repo, price service and logger
store.register("productService", () => {
    const repo = store.get<ProductRepo>("productRepo");
    const pricing = store.get<PriceService>("priceService");
    const log = store.get<typeof Log>("logger");

    return {
        getById: (id: number) => {
            log.debug("ProductService.getById", { id });
            const product = repo.findById(id);
            if (!product) return null;
            const price = pricing.calculate(product.basePrice, product.category);
            return { ...product, price };
        }
    };
});
```

`src/routes/store.ts`, imported in `app.ts` before `startServer()`:

```typescript
import { Router } from "tina4-nodejs";
import { store } from "../store/container";

Router.get("/api/store/{id:int}", async (req, res) => {
    const id = req.params.id;
    const productService = store.get<{ getById: (id: number) => unknown }>("productService");
    const product = productService.getById(id);

    if (!product) {
        return res.status(404).json({ error: `Product ${id} not found` });
    }

    return res.json(product);
});
```

---

## 13. Gotchas

### 1. Registering after first get()

If you call `get("db")` before `register("db", ...)`, the container throws. There is no lazy fallback.

**Fix:** Register all services at application startup before any code calls `get()`. Keep all registrations in one file (`src/container.ts`) that is imported first.

### 2. Circular dependencies

`serviceA` depends on `serviceB`, which depends on `serviceA`. Each factory calls the other until Node throws `RangeError: Maximum call stack size exceeded`.

**Fix:** Circular dependencies indicate a design problem. Extract shared logic into a third service that neither depends on the other.

### 3. Singletons holding stale state

A singleton database connection created at startup may become invalid if the database server restarts. Every `get()` returns the same dead connection.

**Fix:** Implement reconnect logic inside the singleton service, not outside it. The container manages the lifecycle; the service manages its own health.

### 4. Over-registering transient services

Registering everything as transient creates a new instance on every `get()` call, including heavyweight services with connection pools.

**Fix:** Use `singleton()` for anything that is expensive to create or that holds persistent state. Use `register()` only for services that must be fresh per request.
