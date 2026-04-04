# End-to-End Trace: `GET /users` (route-separation example)

### 1. TCP → Node.js HTTP
```
Client: GET /users HTTP/1.1
  → Node.js http.createServer() receives the TCP packet
  → Creates raw IncomingMessage (req) and ServerResponse (res)
  → Calls app(req, res)  ← app is the Express function itself
```

---

### 2. `app.handle()` — `lib/application.js:152`
```js
app.handle = function handle(req, res, callback) {
  var done = finalhandler(req, res, ...)       // catch-all 404/500 fallback

  res.setHeader('X-Powered-By', 'Express')    // adds header

  req.res = res                                // circular cross-refs
  res.req = req

  Object.setPrototypeOf(req, this.request)    // injects lib/request.js helpers
  Object.setPrototypeOf(res, this.response)   // injects lib/response.js helpers

  res.locals = Object.create(null)            // per-request locals

  this.router.handle(req, res, done)          // hands off to Router (npm: router)
}
```

---

### 3. Router walks the middleware stack (external `router` package)

The stack was built at startup by `examples/route-separation/index.js`:

| # | Layer | Registered via | Action on `GET /users` |
|---|---|---|---|
| 1 | `morgan` logger | `app.use(logger('dev'))` | Logs method+url, calls `next()` |
| 2 | `methodOverride` | `app.use(methodOverride('_method'))` | No `_method` param, calls `next()` |
| 3 | `cookieParser` | `app.use(cookieParser())` | Parses `Cookie` header → `req.cookies`, calls `next()` |
| 4 | `express.urlencoded` | `app.use(express.urlencoded(...))` | No body (GET), calls `next()` |
| 5 | `express.static` | `app.use(express.static(...))` | No file matches `/users`, calls `next()` |
| 6 | Route `GET /` | `app.get('/', site.index)` | Path `/` ≠ `/users`, skip |
| 7 | Route `GET /users` | `app.get('/users', user.list)` | **Path matches → dispatch** |

---

### 4. Route dispatch → `user.list`

The Router matches Layer 7, unwraps its `Route`, and calls the `GET` handler:

```js
// examples/route-separation/user.js
exports.list = function(req, res) {
  res.render('users', { title: 'Users', users: users });
};
```

`users` is an in-memory array:
```js
var users = [
  { name: 'TJ',   email: 'tj@vision-media.ca' },
  { name: 'Tobi', email: 'tobi@vision-media.ca' }
];
```

---

### 5. `res.render()` → `lib/response.js` → `app.render()` — `lib/application.js:522`

```js
app.render = function render(name, options, callback) {
  var renderOptions = { ...this.locals, ...opts._locals, ...opts }
  // name = 'users', merges app.locals + res.locals + { title, users }

  var view = new View('users', {
    defaultEngine: 'ejs',          // set via app.set('view engine', 'ejs')
    root: '<app>/views',
    engines: this.engines
  });
  // Resolves to: examples/route-separation/views/users.ejs

  tryRender(view, renderOptions, done);
}
```

---

### 6. `view.render()` → `lib/view.js` → EJS engine

```
lib/view.js calls: engine(view.path, options, callback)
  → EJS reads views/users.ejs from disk
  → Interpolates { title: 'Users', users: [{...}, {...}] }
  → Returns rendered HTML string
```

---

### 7. `res.send(html)` → `lib/response.js`

```js
res.send(body)
  → sets Content-Type: text/html; charset=utf-8
  → computes ETag (weak hash of body)  ← via etag package
  → sets Content-Length
  → calls res.end(body)  ← Node.js ServerResponse flushes TCP socket
```

---

### 8. Client receives response

```
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: text/html; charset=utf-8
ETag: W/"..."
Content-Length: <n>

<html>...user list...</html>
```

---

### Full call stack summary

```
TCP in
 └─ http.Server callback → app(req, res)
     └─ app.handle()                          lib/application.js:152
         ├─ setPrototypeOf req → request.js   lib/request.js
         ├─ setPrototypeOf res → response.js  lib/response.js
         └─ router.handle()                   npm:router
             ├─ morgan        → next()
             ├─ methodOverride→ next()
             ├─ cookieParser  → next()
             ├─ urlencoded    → next()
             ├─ static        → next()
             └─ Route GET /users
                 └─ user.list()               route-separation/user.js
                     └─ res.render('users')   lib/response.js
                         └─ app.render()      lib/application.js:522
                             └─ view.render() lib/view.js
                                 └─ ejs(views/users.ejs)
                                     └─ res.send(html)
                                         └─ res.end()
TCP out
```
