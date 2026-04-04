# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run the full test suite
npm test

# Run a single test file
npx mocha test/app.listen.js

# Run tests with coverage
npm run test-ci

# Lint the code
npm run lint

# Auto-fix lint issues
npm run lint:fix
```

## Architecture

Express is a minimal Node.js HTTP web framework. The core source lives in `lib/` with six files:

- `lib/express.js` — factory function; creates app instances and exports middleware constructors
- `lib/application.js` — the `app` prototype; handles settings, middleware mounting (`use`), routing, and rendering
- `lib/request.js` — extends Node's `IncomingMessage` with helpers (params, query, headers, etc.)
- `lib/response.js` — extends Node's `ServerResponse` with helpers (send, json, redirect, render, etc.)
- `lib/router/` — the routing layer (`index.js` is the Router, `route.js` is a Route, `layer.js` matches path patterns)
- `lib/view.js` — template engine resolution and rendering
- `lib/utils.js` — shared utilities

**Request lifecycle:** `app.handle()` → Router processes middleware stack → Route dispatches to method handlers → response methods send to client.

**Routing model:** Router contains an ordered stack of Layers. Each Layer wraps either middleware or a Route. A Route has its own per-method handler stack. `app.use()` adds middleware Layers; `app.get/post/…()` creates a Route Layer.

## Tests

Tests use Mocha + Supertest. Unit tests are in `test/` (one file per feature area). Acceptance tests in `test/acceptance/` exercise full example apps end-to-end.

`test/support/env.js` sets `NODE_ENV=test` and suppresses certain deprecation warnings — it is loaded automatically by the Mocha config.

## Code Style

ES2022, 2-space indentation, enforced by ESLint (`.eslintrc.yml`). Use `node:buffer`, `node:path`, etc. (the `node:` prefix) for built-in imports. ESLint runs as part of CI and will fail on errors.
