# Express.js Architecture

Flowchart showing the system layers of the Express.js framework.

```mermaid
flowchart TD
    Client(["HTTP Client"])

    subgraph Node["Node.js HTTP Module"]
        HTTP["http.createServer()"]
    end

    subgraph App["Application Layer — lib/application.js"]
        AppHandle["app.handle()"]
        Settings["Settings & Config\n(trust proxy, view engine, etc.)"]
        Render["app.render() → lib/view.js"]
    end

    subgraph RouterLayer["Router Layer — lib/router/index.js"]
        Stack["Middleware Stack\n(ordered Layer array)"]
        LayerMatch["lib/router/layer.js\npath-pattern matching"]
        Route["lib/router/route.js\nper-method handler chain"]
    end

    subgraph ReqRes["Request / Response Layer"]
        Req["lib/request.js\nextends IncomingMessage\n(params, query, ip, accepts…)"]
        Res["lib/response.js\nextends ServerResponse\n(send, json, redirect, render…)"]
    end

    subgraph Deps["Runtime Dependencies"]
        direction LR
        Parsing["Parsing\nbody-parser · qs\nparseurl · cookie\nrange-parser"]
        Response["Response\nsend · serve-static\netag · fresh · mime-types\ncontent-disposition"]
        Infra["Infrastructure\nfinalhandler · http-errors\non-finished · debug · depd"]
    end

    subgraph Published["Published to npm"]
        index["index.js"]
        LibDir["lib/"]
    end

    Client -->|"TCP request"| HTTP
    HTTP -->|"IncomingMessage + ServerResponse"| AppHandle
    AppHandle --> Settings
    AppHandle --> Stack
    Stack --> LayerMatch
    LayerMatch -->|"match"| Route
    LayerMatch -->|"no match / next()"| Stack
    Route --> Req
    Route --> Res
    Res -->|"template"| Render
    Res -->|"TCP response"| Client

    Req -.->|"uses"| Parsing
    Res -.->|"uses"| Response
    AppHandle -.->|"uses"| Infra

    index --> LibDir
```

## Layer Breakdown

| Layer | Files | Responsibility |
|---|---|---|
| **Node HTTP** | Node built-in | Raw TCP socket, `IncomingMessage`, `ServerResponse` |
| **Application** | `lib/application.js`, `lib/view.js` | App settings, middleware mounting, template rendering |
| **Router** | `lib/router/index.js`, `route.js`, `layer.js` | Ordered middleware stack, path matching, method dispatch |
| **Req/Res** | `lib/request.js`, `lib/response.js` | Augmented request/response with Express helpers |
| **Dependencies** | npm packages | Parsing, response helpers, error handling, debugging |
