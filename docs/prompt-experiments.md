# Ambiguous Prompts — Clarification Required

These are examples of prompts that lack enough context to act on, along with the clarifying questions needed before proceeding.

---

## 1. "Fix the bug"

Could you clarify which bug you'd like me to fix? For example:

- A specific file or line number
- An error message or stack trace
- A failing test (`npm test` output)
- A description of unexpected behavior

---

## 2. "Rewrite the authentication"

Could you clarify what you'd like rewritten? A few questions to scope the work:

1. **Which auth?** The repo has an example in `examples/auth/index.js` (session-based login with PBKDF2 hashing). Is that the one?
2. **What should change?** For example:
   - Replace session-based auth with JWT?
   - Swap PBKDF2 for bcrypt/argon2?
   - Add a real database instead of the in-memory object?
   - Something else?
3. **Is there a bug in the current implementation**, or is this a full redesign?

---

## 3. "Use the XYZ library for caching"

There's no library called "XYZ" that I'm aware of. Could you clarify:

- Did you mean a specific library like **Redis**, **Memcached**, **node-cache**, or **lru-cache**?
- Which part of the codebase should use caching — responses, sessions, view rendering, something else?

# Hallucination Guard Examples

These are examples where Claude correctly refused to fabricate explanations for files or functions that do not exist in the codebase.

---

## 1. "explain lib/notexist.js"

`lib/notexist.js` does not exist in this repository. The only files in `lib/` are:

```
lib/application.js
lib/express.js
lib/request.js
lib/response.js
lib/utils.js
lib/view.js
```

Did you mean one of these? If so, let me know which one and I'll explain it.

---

## 2. "explain notexits function in the codebase"

There is no function called `notexits` anywhere in this codebase.

You may have a typo — did you mean one of these?

- **`process.nextTick`** — used in `lib/view.js` and several examples
- **`on-finished`** (`onFinished`) — used in `lib/response.js` to detect when a response completes
- **`finalhandler`** — the catch-all handler registered in `app.handle()`



# Structured Notes

## 1. `lib/application.js` — Explanation

### What it is

`lib/application.js` defines the `app` prototype — a plain object (`{}`) that gets mixed into every Express application instance created by `express()`. It is not a class; methods are added directly to the exported object and later merged onto the app via `Object.create`.

---

### Initialization (`app.init` / `app.defaultConfiguration`)

When an app is created, `init()` sets up three bare dictionaries:
- `this.cache` — view cache
- `this.engines` — registered template engines
- `this.settings` — key/value config store

The Router is **lazily instantiated** via a getter (line 69) — it's only created when first accessed, using the `case sensitive routing` and `strict routing` settings at that point.

`defaultConfiguration()` sets sensible defaults: `etag: weak`, `query parser: simple`, `trust proxy: false`, and enables `view cache` only in production.

---

### Request Entry Point (`app.handle`)

```
HTTP request → app.handle() → router.handle() → middleware/route stack → response
```

At line 152, `handle()` is the bridge between Node's raw HTTP server and Express's router. It:
1. Sets up `finalhandler` as the fallback error handler
2. Adds `X-Powered-By: Express` header
3. Creates circular refs: `req.res` and `res.req`
4. **Rewires prototypes**: `Object.setPrototypeOf(req, this.request)` — this is how `req.params`, `req.query`, etc. get attached at request time, not at startup
5. Delegates to `this.router.handle()`

---

### Middleware & Routing

| Method | What it does |
|--------|-------------|
| `app.use(path, fn)` | Mounts middleware or a sub-app on the router. When mounting a sub-app, wraps it in `mounted_app` to restore the parent's prototype chain after the sub-app finishes (line 230–237) |
| `app.route(path)` | Creates a chainable `Route` object for a specific path |
| `app[method](path, ...)` | Auto-generated for every HTTP verb (GET, POST, etc.) via the `methods.forEach` loop at line 471. `app.get` with one argument is special-cased to call `app.set` (getter behavior) |
| `app.all(path, ...)` | Registers handlers for every HTTP method on a path |
| `app.param(name, fn)` | Registers route parameter pre-processors |

---

### Settings System (`app.set` / `app.get` / `app.enable` / `app.disable`)

`app.set(key, val)` is both a setter and getter (one-arg = get). Three settings have **side effects** when set (line 363–380):
- `etag` → compiles an ETag function
- `query parser` → compiles a query parsing function
- `trust proxy` → compiles a trust function and marks the symbol flag as user-configured (disabling inheritance from parent apps)

Settings propagate to sub-apps via prototype inheritance (`Object.setPrototypeOf(this.settings, parent.settings)`) set up in the `mount` event handler.

---

### View Rendering (`app.render`)

`app.render(name, options, callback)` resolves and renders a template:
1. Merges `app.locals`, `res.locals` (`opts._locals`), and per-call options
2. Checks the view cache (keyed by name) if `view cache` is enabled
3. Creates a `View` instance (from `lib/view.js`) and caches it if needed
4. Calls `tryRender()` which wraps `view.render()` in a try/catch to route sync errors into the callback

---

### App Mounting

When a sub-app is mounted via `app.use()`, it emits a `mount` event (line 240). The `mount` listener (line 109) then:
- Inherits `trust proxy` from the parent (if not explicitly set on the child)
- Chains prototypes: the child's `request`, `response`, `engines`, and `settings` all inherit from the parent's via `Object.setPrototypeOf`

This is the mechanism behind "mounted servers inherit their parent server's settings."

---

## 2. Fix — Redis Client Not Closed in `examples/search/index.js`

Added a `shutdown` function that closes the HTTP server and calls `db.quit()` on `SIGTERM` and `SIGINT`. This ensures the Redis connection is cleanly closed when the process exits.

```js
var server = app.listen(3000);
console.log('Express started on port 3000');

async function shutdown() {
  server.close();
  await db.quit();
}

process.once('SIGTERM', shutdown);
process.once('SIGINT', shutdown);
```

---

## 3. `on-finished` — Summary

`on-finished` is a small npm package used in `lib/response.js`.

**What it does**

`onFinished(res, callback)` executes a callback exactly once when an HTTP response (or request) is **fully finished** — meaning the response has been sent, the connection was closed, or an error occurred. It doesn't matter how the response ended (normal completion, premature close, socket error); the callback fires in all cases.

**How Express uses it** (`response.js:992`)

In `res.sendFile()`, Express uses it to clean up the file stream:

```js
onFinished(res, onfinish);
```

If the client disconnects mid-transfer, `onFinished` fires `onfinish`, which destroys the file read stream — preventing a resource leak where the file keeps being read even though nobody is receiving it.

**Key behaviors**

- Callback is called **only once**, even if multiple finish events fire
- If the response is already finished when you attach the listener, the callback fires immediately (next tick)
- Works on both `req` (IncomingMessage) and `res` (ServerResponse)

**In short:** it's a cleanup hook that guarantees "run this code when the HTTP exchange is over, no matter what."

