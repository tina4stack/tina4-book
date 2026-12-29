# Chapter 26: DI Container

## 1. The Problem with Global State

Without dependency injection, your route handlers create their own service instances:

```php
<?php
use Tina4\Router;
use Tina4\Database\Database;
use Tina4\Messenger;
use Tina4\Api;

Router::post('/api/orders', function ($request, $response) {
    $db       = new Database(getenv('TINA4_DATABASE_URL'));
    $mailer   = new Messenger(host: getenv('TINA4_MAIL_HOST'), port: (int) getenv('TINA4_MAIL_PORT'));
    $payments = new Api('https://api.stripe.com', bearerToken: getenv('STRIPE_SECRET_KEY'));
    // ...
});
```

Every handler creates fresh instances. Configuration is duplicated. A test cannot hand this handler a throwaway database or the payment provider's sandbox without changing the environment for the whole process. The code is tightly coupled to concrete implementations.

Dependency injection inverts this. You register services once. The container creates and manages them. Handlers receive what they need without knowing how it was constructed.

Tina4 provides a built-in `Container` class. No Reflection-based auto-wiring complexity. Register factories. Retrieve by name. Singletons for shared instances.

---

## 2. Creating a Container

```php
<?php
use Tina4\Container;

$container = new Container();
```

The container is an empty registry. Register services into it. Retrieve them by name.

---

## 3. register() - Transient Services

`register()` stores a factory callable. Each call to `get()` invokes the factory and returns a new instance.

```php
<?php
use Tina4\Container;

$container = new Container();

// Register a factory for a database connection
$container->register('db', function () {
    return new \Tina4\Database\Database(getenv('TINA4_DATABASE_URL'));
});

// Each get() creates a new instance
$db1 = $container->get('db');
$db2 = $container->get('db');

var_dump($db1 === $db2);   // bool(false) -- different instances
```

Use transient services when you need isolated instances per request or per operation.

---

## 4. singleton() - Shared Instances

`singleton()` stores a factory that runs once. Every call to `get()` returns the same instance.

```php
<?php
use Tina4\Container;

$container = new Container();

// Register as singleton -- created once, reused everywhere
$container->singleton('mailer', function () {
    return new \Tina4\Messenger(
        host:     getenv('TINA4_MAIL_HOST'),
        port:     (int) getenv('TINA4_MAIL_PORT'),
        username: getenv('TINA4_MAIL_USERNAME') ?: null,
        password: getenv('TINA4_MAIL_PASSWORD') ?: null
    );
});

$container->singleton('queue', function () {
    return new \Tina4\Queue(topic: 'emails');
});

// Same instance every time
$m1 = $container->get('mailer');
$m2 = $container->get('mailer');

var_dump($m1 === $m2);   // bool(true) -- same instance
```

`Messenger` takes its settings as constructor arguments. With none, it reads `TINA4_MAIL_*` from `.env`.

Use singletons for services that are expensive to create (database pools, HTTP clients, email configuration) or must share state (queues, event buses).

---

## 5. get() and has()

`get()` retrieves a service by name. `has()` checks existence before retrieving.

```php
<?php
use Tina4\Container;

$container = new Container();
$container->singleton('db', fn() => new \Tina4\Database\Database(getenv('TINA4_DATABASE_URL')));

// Check before retrieving
if ($container->has('db')) {
    $db = $container->get('db');
}

// Throws \RuntimeException if name not registered
try {
    $missing = $container->get('nonexistent');
} catch (\RuntimeException $e) {
    echo $e->getMessage();  // "Service not registered: nonexistent"
}
```

---

## 6. Services Depending on Other Services

A factory takes no arguments. Bring the container in with `use` and get dependencies from it:

```php
<?php
use Tina4\Api;
use Tina4\Container;
use Tina4\Database\Database;
use Tina4\Log;
use Tina4\Messenger;

class OrderService {
    public function __construct(
        private Database $db,
        private Api $payments,
        private Messenger $mailer
    ) {}

    public function place(string $email, float $total): array {
        $charge = $this->payments->post('/v1/payment_intents', ['amount' => (int) round($total * 100), 'currency' => 'usd']);
        if ($charge['error'] !== null || !in_array($charge['http_code'], [200, 201], true)) {
            Log::error('Payment failed', ['email' => $email, 'total' => $total]);
            throw new \RuntimeException('Payment failed');
        }

        $this->db->execute(
            'INSERT INTO orders (email, total, payment_intent) VALUES (?, ?, ?)',
            [$email, $total, $charge['body']['id']]
        );
        $orderId = $this->db->getLastId();

        $this->mailer->send($email, 'Order Confirmation', "Your order #{$orderId} has been placed.");
        Log::info('Order created', ['order_id' => $orderId]);

        return ['order_id' => $orderId, 'total' => $total];
    }

    public function find(int $id): ?array {
        return $this->db->fetchOne('SELECT * FROM orders WHERE id = ?', [$id]);
    }
}

$container = new Container();

$container->singleton('db', fn() => new Database(getenv('TINA4_DATABASE_URL')));
$container->singleton('payments', fn() => new Api(
    getenv('PAYMENTS_URL') ?: 'https://api.stripe.com',
    bearerToken: getenv('STRIPE_SECRET_KEY') ?: null
));
$container->singleton('mailer', fn() => new Messenger());

// OrderService depends on db, payments and mailer
$container->register('order_service', function () use ($container) {
    return new OrderService(
        db:       $container->get('db'),
        payments: $container->get('payments'),
        mailer:   $container->get('mailer')
    );
});
```

Services are composed through the container. Each service is unaware of how its dependencies were built. `order_service` is transient, so every `get()` builds one from whatever `db`, `payments` and `mailer` are registered at that moment.

`$charge` is the array every `Api` call returns: `http_code`, `body` (the parsed JSON), `headers` and `error`.

---

## 7. Binding a Container to Route Handlers

Keep the registrations in `src/bootstrap.php`, which returns the container (section 9 shows the whole file). The routes file gets the container from it:

```php
<?php
use Tina4\Router;

// src/routes/orders.php
$container = require __DIR__ . '/../bootstrap.php';

Router::post('/api/orders', function ($request, $response) use ($container) {
    $body = $request->body;

    try {
        $order = $container->get('order_service')->place($body['email'], (float) $body['total']);
    } catch (\RuntimeException $e) {
        return $response->json(['error' => $e->getMessage()], 402);
    }

    return $response->json($order, 201);
});

Router::get('/api/orders/{id:int}', function ($request, $response) use ($container) {
    $order = $container->get('order_service')->find((int) $request->params['id']);

    if ($order === null) {
        return $response->json(['error' => 'Order not found'], 404);
    }

    return $response->json(['order' => $order]);
});
```

Each `require` runs `bootstrap.php` again and returns a new container, so require it once per process: here, from the one routes file that uses it.

---

## 8. reset() - Testing

`reset()` clears all registrations:

```php
<?php
use Tina4\Container;

$container = new Container();
$container->singleton('db', fn() => new \Tina4\Database\Database('sqlite::memory:'));

$container->reset();

var_dump($container->has('db'));   // bool(false)
```

A test needs the same services as production, but cheap ones it can throw away. Because the handler asks the container, a test swaps a registration for a real alternative and the handler never notices:

| Service | Production | Test |
|---------|------------|------|
| `db` | Your app database | An in-memory SQLite database, new for every test |
| `mailer` | Your mail provider | A mail server on your machine, such as GreenMail |
| `payments` | `https://api.stripe.com` | The provider's sandbox |

Nothing here is a fake. The in-memory database runs real SQL. The local mail server receives real email. The sandbox answers real HTTP requests.

Stripe's test mode is a sandbox. So is a small Tina4 app on your machine that answers the one call your code makes. Create one with `tina4 init php payments-sandbox` and give it this route:

```php
<?php
// payments-sandbox/src/routes/payment_intents.php
use Tina4\Router;

Router::post('/v1/payment_intents', function ($request, $response) {
    return $response->json(['id' => 'pi_test_' . time(), 'amount' => $request->body['amount'] ?? null, 'status' => 'succeeded']);
})->noAuth();
```

Start it with `tina4 serve --port 7200`. Then the test registers the real services:

```php
<?php
// tests/OrdersTest.php
require __DIR__ . '/../vendor/autoload.php';
require __DIR__ . '/../src/routes/orders.php';   // registers the routes and gives us $container

use Tina4\Api;
use Tina4\Auth;
use Tina4\Database\Database;
use Tina4\Messenger;
use Tina4\TestClient;

function check(bool $ok, string $what): void {
    if (!$ok) {
        throw new \RuntimeException("FAILED: {$what}");
    }
    echo "ok - {$what}\n";
}

$sandbox  = getenv('PAYMENTS_SANDBOX') ?: '127.0.0.1:7200';
$smtpHost = '127.0.0.1';

$client = new TestClient();   // loads .env, as the server does

$db = new Database('sqlite::memory:');
$db->execute('CREATE TABLE orders (id INTEGER PRIMARY KEY AUTOINCREMENT, email TEXT, total REAL, payment_intent TEXT)');
$container->singleton('db', fn() => $db);
$container->singleton('mailer', fn() => new Messenger(host: $smtpHost, port: 4025, encryption: 'none', fromAddress: 'shop@example.test'));
$container->singleton('payments', fn() => new Api("http://{$sandbox}", allowHosts: [$sandbox]));

$email = 'buyer-' . time() . '@example.test';
$res = $client->post('/api/orders', json: ['email' => $email, 'total' => 19.99],
    headers: ['Authorization' => 'Bearer ' . Auth::getToken(['user_id' => 1])]);

check($res->status === 201, 'order created');

$order = $db->fetchOne('SELECT * FROM orders WHERE id = ?', [$res->json()['order_id']]);
check($order['email'] === $email, 'order saved in the database');
check(str_starts_with($order['payment_intent'], 'pi_test_'), 'charged through the sandbox');

$inbox = (new Messenger(imapHost: $smtpHost, imapPort: 4143, imapEncryption: 'none',
                        imapUsername: $email, imapPassword: $email))->inbox();
check(array_column($inbox, 'subject') === ['Order Confirmation'], 'confirmation email delivered');
```

Run it with `php tests/OrdersTest.php`, with the sandbox and the mail server running. A failed `check()` throws, so the script stops with a non-zero exit code. Plain `assert()` is not enough here: with PHP's production setting `zend.assertions = -1`, it does nothing at all.

Each registration points at something real and local:

- `sqlite::memory:` is a full SQLite database that lives only as long as the connection. Every test gets an empty one, so tests cannot see each other's rows.
- GreenMail accepts mail for any address and opens a mailbox for it, with the address as both login and password. The test reads that mailbox over IMAP to prove the email went out.
- `Api` refuses private addresses such as `127.0.0.1` by default, a guard against server-side request forgery. `allowHosts` opens exactly the sandbox's host and port, so the guard stays on for everything else.

The handler code is the same in production and in the test. The container is the only seam.

---

## 9. A Full App Bootstrap

`src/bootstrap.php` - all services registered in one place:

```php
<?php
use Tina4\Api;
use Tina4\Container;
use Tina4\Database\Database;
use Tina4\Messenger;
use Tina4\Queue;

require_once __DIR__ . '/OrderService.php';

$container = new Container();

// Infrastructure
$container->singleton('db', fn() => new Database(getenv('TINA4_DATABASE_URL')));
$container->singleton('queue', fn() => new Queue(topic: 'emails'));
$container->singleton('mailer', fn() => new Messenger());
$container->singleton('payments', fn() => new Api(
    getenv('PAYMENTS_URL') ?: 'https://api.stripe.com',
    bearerToken: getenv('STRIPE_SECRET_KEY') ?: null
));

// Domain services
$container->register('order_service', function () use ($container) {
    return new OrderService(
        db:       $container->get('db'),
        payments: $container->get('payments'),
        mailer:   $container->get('mailer')
    );
});

return $container;
```

`src/OrderService.php` holds the `OrderService` class from section 6. Keep it outside `src/routes/`, so route discovery does not load it a second time.

---

## 10. Gotchas

### 1. Circular dependencies

**Problem:** Service A depends on B, and B depends on A. The container loops forever.

**Cause:** A circular dependency in your service graph.

**Fix:** Introduce a third service that both A and B depend on, or restructure to break the cycle. The container does not detect cycles automatically; PHP stops with a fatal error once the recursion runs out of memory.

### 2. Forgetting to use singleton for stateful services

**Problem:** Two calls to `$container->get('mailer')` produce two SMTP connections.

**Cause:** Registered with `register()` instead of `singleton()`.

**Fix:** Use `singleton()` for any service where a single shared instance is correct. Use `register()` only when you explicitly need a new instance each time.

### 3. Not resetting between tests

**Problem:** A singleton registered in test A bleeds into test B.

**Cause:** Tests share the same container instance without calling `reset()`.

**Fix:** Create a fresh `new Container()` or call `$container->reset()` in `setUp()` in each test class.

### 4. Storing request-scoped data in a singleton

**Problem:** User A's request data appears in User B's response.

**Cause:** A singleton service stores per-request state (current user, request context) on the instance itself.

**Fix:** Singletons must be stateless or explicitly scoped. Pass per-request data as method arguments rather than storing it on the service instance.
