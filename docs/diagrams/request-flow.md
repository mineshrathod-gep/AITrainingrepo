# Express.js Request Flow

Sequence diagram showing the lifecycle of an HTTP request through the Express.js framework.

```mermaid
sequenceDiagram
    actor Client
    participant Node as Node.js HTTP
    participant App as application.js<br/>app.handle()
    participant Router as router/index.js<br/>Router
    participant Layer as router/layer.js<br/>Layer
    participant Route as router/route.js<br/>Route
    participant MW as Middleware<br/>(user-defined)
    participant Req as request.js
    participant Res as response.js
    participant View as view.js

    Client->>Node: TCP request
    Node->>Req: extend IncomingMessage
    Node->>Res: extend ServerResponse
    Node->>App: app.handle(req, res)

    App->>Router: router.handle(req, res, finalhandler)

    loop Walk middleware stack
        Router->>Layer: layer.match(req.path)
        alt no match
            Layer-->>Router: skip → next()
        else match
            Layer-->>Router: matched
            alt Layer is plain middleware
                Router->>MW: fn(req, res, next)
                MW-->>Router: next() or done
            else Layer is a Route
                Router->>Route: route.dispatch(req, res, next)
                Route->>MW: handler(req, res, next)
                MW-->>Route: next() or done
            end
        end
    end

    alt res.render() called
        Res->>View: view.render(name, options)
        View->>View: resolve template file
        View-->>Res: rendered HTML string
    end

    Res->>Node: res.end() / stream
    Node->>Client: TCP response

    alt error thrown / next(err)
        Router->>App: error middleware (4-arg)
        App->>Res: res.status(500).send()
        alt no error middleware
            App->>Node: finalhandler(err)
            Node->>Client: 500 response
        end
    end
```

## Key Flow Notes

- **`next()`** — calling it inside any middleware/handler tells the Router to advance to the next Layer in the stack.
- **`next(err)`** — passing an error skips normal middleware and jumps straight to 4-argument error handlers `(err, req, res, next)`.
- **`finalhandler`** — the catch-all registered by `app.handle()` at the bottom of the stack; sends a 404 if nothing responded, or a 500 if an unhandled error bubbles up.
- **`view.js`** — only enters the flow when `res.render()` is called; it resolves the template file path and delegates actual rendering to the configured template engine.
