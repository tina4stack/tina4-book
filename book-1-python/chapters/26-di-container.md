# Chapter 26: DI Container

## 1. Stop Constructing Dependencies Inside Your Code

```python
import os
from tina4_python.core.router import post
from tina4_python.database import Database
from tina4_python.messenger import Messenger
from tina4_python.api import Api

@post("/api/orders")
async def create_order(request, response):
    db = Database(os.environ["TINA4_DATABASE_URL"])    # opened inside the route
    mailer = Messenger()                                # configured inline
    payments = Api("https://api.stripe.com",            # provider hardcoded
                   bearer_token=os.environ["STRIPE_SECRET_KEY"])
    ...
```

Every route constructs its own dependencies. A test cannot hand this route a throwaway database or the payment provider's sandbox without changing the environment for the whole process. Swapping the payment provider means touching every route that uses it.

A DI container moves construction out of the route. You register services once, at startup. Routes ask the container for what they need by name.

---

## 2. The Container Class

```python
from tina4_python.container import Container

container = Container()
```

The `Container` is a lightweight registry. It does not scan files, read XML, or require annotations on your classes. You register explicitly. You retrieve explicitly.

---

## 3. register() - Transient Services

A transient service creates a new instance every time `get()` is called:

```python
from tina4_python.container import Container
from tina4_python.messenger import Messenger

container = Container()

# Register a factory function
container.register("mailer", lambda: Messenger())

# Each call creates a fresh instance
mailer1 = container.get("mailer")
mailer2 = container.get("mailer")

assert mailer1 is not mailer2  # Different objects
```

Use transient registration for services that must not share state: request-scoped objects and disposable clients.

---

## 4. singleton() - Cached Services

A singleton creates the instance once and returns the same object on every subsequent call:

```python
import os
from tina4_python.container import Container
from tina4_python.api import Api

container = Container()

# Register a singleton factory
container.singleton("payments", lambda: Api(
    "https://api.stripe.com",
    bearer_token=os.environ["STRIPE_SECRET_KEY"],
    timeout=15
))

# Both calls return the exact same object
gw1 = container.get("payments")
gw2 = container.get("payments")

assert gw1 is gw2  # Same object
```

Use singleton registration for: database connections, HTTP clients, configuration objects, external service adapters.

---

## 5. get() and has()

```python
# Retrieve a service
payments = container.get("payments")

# Check before retrieving
if container.has("mailer"):
    mailer = container.get("mailer")
```

`get()` raises `KeyError` if the service is not registered. `has()` lets you check first, or use it to provide a default:

```python
mailer = container.get("mailer") if container.has("mailer") else None
```

---

## 6. reset()

Clear the singleton cache without removing registrations. The next `get()` builds a fresh instance:

```python
from tina4_python.database import Database

container.singleton("db", lambda: Database("sqlite::memory:"))
first = container.get("db")

container.reset()

assert container.has("db")         # still registered
assert container.get("db") is not first  # a new connection
```

`reset()` clears all cached singletons. Transient registrations are unaffected (they never cache). `reset_all()` clears the registrations too.

---

## 7. Building a Service Container for Your App

Define your container in one place:

```python
# src/services.py
import os
from tina4_python.container import Container
from tina4_python.database import Database
from tina4_python.messenger import Messenger
from tina4_python.api import Api

container = Container()

# Database connection (singleton -- one connection reused)
container.singleton("db", lambda: Database(os.environ["TINA4_DATABASE_URL"]))

# Payment provider (singleton -- one client, shared config)
container.singleton("payments", lambda: Api(
    os.environ.get("PAYMENTS_URL", "https://api.stripe.com"),
    bearer_token=os.environ.get("STRIPE_SECRET_KEY", ""),
    timeout=15
))

# Email (singleton -- configured from TINA4_MAIL_* in .env)
container.singleton("mailer", lambda: Messenger())
```

The factories are lambdas, so nothing connects until a route first asks for the service.

---

## 8. Using the Container in a Route

```python
# src/routes/orders.py
from tina4_python.core.router import post
from tina4_python.debug import Log
from src.services import container


@post("/api/orders")
async def create_order(request, response):
    body = request.body

    if not body.get("email") or not body.get("items"):
        return response({"error": "email and items are required"}, 400)

    db = container.get("db")
    payments = container.get("payments")
    mailer = container.get("mailer")

    total = round(sum(item.get("price", 0) * item.get("quantity", 1) for item in body["items"]), 2)

    # Charge payment
    charge = payments.post("/v1/payment_intents", {
        "amount": int(total * 100),
        "currency": "usd"
    })

    if charge["error"] or charge["http_code"] not in (200, 201):
        Log.error("Payment failed", email=body["email"], total=total)
        return response({"error": "Payment failed"}, 402)

    db.execute(
        "INSERT INTO orders (email, total, payment_intent) VALUES (?, ?, ?)",
        [body["email"], total, charge["body"]["id"]]
    )
    order_id = db.get_last_id()

    # Send confirmation
    mailer.send(body["email"], "Order Confirmation",
                f"Your order #{order_id} of ${total} has been placed.")

    Log.info("Order created", order_id=order_id, total=total)

    return response({"order_id": order_id, "total": total}, 201)
```

`payments.post` returns a dict: `http_code`, `body` (the parsed JSON), `headers` and `error`.

---

## 9. Testing with the Container

A test needs the same services as production, but cheap ones it can throw away. Because the route asks the container, a test swaps a registration for a real alternative and the route never notices:

| Service | Production | Test |
|---------|------------|------|
| `db` | Your app database | An in-memory SQLite database, new for every test |
| `mailer` | Your mail provider | A mail server on your machine, such as GreenMail |
| `payments` | `https://api.stripe.com` | The provider's sandbox |

Nothing here is a fake. The in-memory database runs real SQL. The local mail server receives real email. The sandbox answers real HTTP requests.

Stripe's test mode is a sandbox. So is a small Tina4 app on your machine that answers the one call your code makes. Create one with `tina4 init python payments-sandbox` and give it this route:

```python
# payments-sandbox/src/routes/payment_intents.py
import time
from tina4_python.core.router import post, noauth

@noauth()
@post("/v1/payment_intents")
async def payment_intents(request, response):
    return response({"id": f"pi_test_{int(time.time())}", "amount": request.body.get("amount"), "status": "succeeded"})
```

Start it with `tina4 serve --port 7200`. Then the test registers the real services:

```python
# tests/test_orders.py
import os
import time

import pytest

import app  # noqa: F401  -- builds the app and loads src/routes, as the server does
from tina4_python.api import Api
from tina4_python.auth import get_token
from tina4_python.database import Database
from tina4_python.messenger import Messenger
from tina4_python.test_client import TestClient
from src.services import container

SANDBOX = os.environ.get("PAYMENTS_SANDBOX", "127.0.0.1:7200")
SMTP_HOST = "127.0.0.1"


@pytest.fixture(autouse=True)
def services():
    db = Database("sqlite::memory:")
    db.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY AUTOINCREMENT, email TEXT, total REAL, payment_intent TEXT)")
    container.singleton("db", lambda: db)
    container.singleton("mailer", lambda: Messenger(host=SMTP_HOST, port=4025, encryption="none",
                                                    from_address="shop@example.test"))
    container.singleton("payments", lambda: Api(f"http://{SANDBOX}", allow_hosts=[SANDBOX]))
    yield
    container.reset()


def test_order_is_charged_saved_and_confirmed():
    email = f"buyer-{int(time.time())}@example.test"
    client = TestClient()
    resp = client.post("/api/orders", json={
        "email": email,
        "items": [{"product_id": "KB-001", "quantity": 1, "price": 79.99}]
    }, headers={"Authorization": f"Bearer {get_token({'user_id': 1})}"})

    assert resp.status == 201

    order = container.get("db").fetch_one("SELECT * FROM orders WHERE id = ?", [resp.json()["order_id"]])
    assert order["email"] == email
    assert order["payment_intent"].startswith("pi_test_")

    inbox = Messenger(imap_host=SMTP_HOST, imap_port=4143, imap_encryption="none",
                      imap_username=email, imap_password=email).inbox()
    assert [message["subject"] for message in inbox] == ["Order Confirmation"]
```

Run it with `pytest tests/test_orders.py`, with the sandbox and the mail server running. Each registration points at something real and local:

- `sqlite::memory:` is a full SQLite database that lives only as long as the connection. Every test gets an empty one, so tests cannot see each other's rows.
- GreenMail accepts mail for any address and opens a mailbox for it, with the address as both login and password. The test reads that mailbox over IMAP to prove the email went out.
- `Api` refuses private addresses such as `127.0.0.1` by default, a guard against server-side request forgery. `allow_hosts` opens exactly the sandbox's host and port, so the guard stays on for everything else.

The route code never changes. The container is the only seam.

---

## 10. Exercise: Configurable Notification Service

Build a notification service that can switch between email and a webhook via the container.

### Requirements

1. Define two notifier classes: `EmailNotifier` (sends with `Messenger`) and `WebhookNotifier` (posts to a URL with `Api`), each with a `send(to, message)` method
2. Register the active notifier as `"notifier"` in the container (controlled by a `NOTIFIER` env var)
3. Create `POST /api/notify` that retrieves `"notifier"` from the container and sends a message
4. Write a test that registers the email notifier on a local mail server and checks the message arrived

### Test with:

```bash
# Set NOTIFIER=email or NOTIFIER=webhook in .env
curl -X POST http://localhost:7146/api/notify \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"to": "alice@example.com", "message": "Your order has shipped!"}'
```

---

## 11. Solution

```python
# src/notifiers.py
import os
from tina4_python.api import Api
from tina4_python.messenger import Messenger


class EmailNotifier:
    def __init__(self, messenger):
        self.messenger = messenger

    def send(self, to, message):
        result = self.messenger.send(to, "Notification", message)
        return {"channel": "email", "to": to, "delivered": result["success"]}


class WebhookNotifier:
    def __init__(self, api):
        self.api = api

    def send(self, to, message):
        result = self.api.post("", {"to": to, "text": message})
        return {"channel": "webhook", "to": to, "delivered": result["error"] is None}


def make_notifier():
    if os.environ.get("NOTIFIER", "email") == "webhook":
        return WebhookNotifier(Api(os.environ["NOTIFY_WEBHOOK_URL"]))
    return EmailNotifier(Messenger())
```

```python
# src/services.py (additions)
from src.notifiers import make_notifier
container.singleton("notifier", make_notifier)
```

```python
# src/routes/notify.py
from tina4_python.core.router import post
from src.services import container

@post("/api/notify")
async def notify(request, response):
    body = request.body

    if not body.get("to") or not body.get("message"):
        return response({"error": "to and message are required"}, 400)

    notifier = container.get("notifier")
    result = notifier.send(body["to"], body["message"])

    return response({"sent": True, **result})
```

```python
# tests/test_notify.py
import time

import app  # noqa: F401
from tina4_python.auth import get_token
from tina4_python.messenger import Messenger
from tina4_python.test_client import TestClient
from src.notifiers import EmailNotifier
from src.services import container


def test_notify_sends_message():
    to = f"bob-{int(time.time())}@example.test"
    container.singleton("notifier", lambda: EmailNotifier(
        Messenger(host="127.0.0.1", port=4025, encryption="none", from_address="shop@example.test")))

    resp = TestClient().post("/api/notify", json={"to": to, "message": "Hello!"},
                             headers={"Authorization": f"Bearer {get_token({'user_id': 1})}"})

    assert resp.status == 200
    assert resp.json()["delivered"] is True
    inbox = Messenger(imap_host="127.0.0.1", imap_port=4143, imap_encryption="none",
                      imap_username=to, imap_password=to).inbox()
    assert inbox[0]["subject"] == "Notification"
    container.reset()
```

---

## 12. Gotchas

### 1. Mutable singleton shared across requests

**Problem:** A singleton holds per-request state and leaks it between concurrent requests.

**Fix:** Use `register()` (transient) for anything that holds request-specific state. Singletons should be stateless or thread-safe.

### 2. reset() removes singleton cache but not registrations

**Problem:** After `container.reset()`, calling `container.has("payments")` still returns `True` but the next `get()` creates a new instance.

**Fix:** This is correct behaviour. `reset()` only clears the cache. The factory function is still registered and will run again on the next `get()`. Call `reset_all()` to remove the registrations as well.

### 3. A factory must not call container.get()

**Problem:** A factory such as `lambda: OrderService(container.get("db"))` never returns. The request hangs.

**Cause:** `get()` holds the container's lock while the factory runs, and the lock is not re-entrant. A `get()` inside a factory waits for that same lock forever. A cycle between two services hangs the same way.

**Fix:** Build what a service needs inside its own factory, or have the service get its dependencies from the container when it uses them, not while it is being built.

### 4. Importing container before .env is loaded

**Problem:** `container.singleton("payments", lambda: Api(bearer_token=os.environ["STRIPE_SECRET_KEY"]))` is safe, but `key = os.environ["STRIPE_SECRET_KEY"]` at the top of `src/services.py` raises `KeyError` if the module is imported before `.env` is loaded.

**Fix:** Read the environment inside the lambda (a lazy factory), so `os.environ` is not touched until `get()` is called.
