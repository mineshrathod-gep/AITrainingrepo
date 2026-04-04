# Express.js ER Diagram

Express.js has no database layer, ORM, or persistent data models. It is a routing and middleware framework that delegates data concerns entirely to the application built on top of it.

The diagram below models the **internal runtime objects** and their structural relationships.

```mermaid
erDiagram
    APPLICATION {
        object settings
        object engines
        object locals
        string mountpath
    }

    ROUTER {
        array stack
        object params
        object options
    }

    LAYER {
        string path
        regexp regexp
        object keys
        function handle
        bool route
    }

    ROUTE {
        string path
        array stack
        object methods
    }

    REQUEST {
        object params
        object query
        object body
        object headers
        object cookies
        string method
        string url
        string ip
    }

    RESPONSE {
        int statusCode
        object locals
        object headers
    }

    VIEW {
        string name
        string ext
        string path
        string root
        function engine
    }

    APPLICATION ||--|| ROUTER : "has one (internal)"
    APPLICATION ||--o{ VIEW : "resolves via render()"
    ROUTER ||--o{ LAYER : "stack contains"
    LAYER ||--o| ROUTE : "wraps (if route layer)"
    ROUTE ||--o{ LAYER : "per-method handler stack"
    REQUEST ||--|| RESPONSE : "paired per HTTP cycle"
    APPLICATION ||--|| REQUEST : "augments IncomingMessage"
    APPLICATION ||--|| RESPONSE : "augments ServerResponse"
```

## Object Reference

| Object | Lifespan | Description |
|---|---|---|
| `APPLICATION` | Process lifetime | Singleton app instance; holds settings, template engines, mounted routers |
| `ROUTER` | Process lifetime | The middleware stack; one per `express()` or `express.Router()` call |
| `LAYER` | Process lifetime | A single entry in a Router's stack — either middleware or a Route wrapper |
| `ROUTE` | Process lifetime | Bound to a path; holds per-HTTP-method handler stacks |
| `REQUEST` | Per HTTP request | Wraps Node's `IncomingMessage`; populated fresh each request |
| `RESPONSE` | Per HTTP request | Wraps Node's `ServerResponse`; discarded after `res.end()` |
| `VIEW` | Per `res.render()` call | Resolves template name → file path → engine |

> **Note:** Actual data models (schemas, entities, migrations) live in your application code or a middleware layer such as Mongoose, Sequelize, or Prisma — not in Express itself.
