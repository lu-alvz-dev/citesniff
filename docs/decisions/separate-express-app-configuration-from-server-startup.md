# Separate Express Application Configuration from HTTP Server Startup

- **Status:** Accepted
- **Decision date:** 2026-10-03
- **Scope:** Backend composition and testability

## Context

The backend needed an executable Express server, but its application configuration also needed to be imported by tests and other backend code.

If application creation and `app.listen()` lived in the same module, importing the application for an integration test would also start a network listener. That would couple tests to process startup and make the HTTP application harder to exercise in isolation.

## Decision

Keep two backend entry points:

```text
server/src/app.ts
server/src/server.ts
```

`app.ts` creates the Express application, registers middleware and routes, and exports the configured application without opening a port.

`server.ts` imports that application, defines the port, and starts the HTTP listener.

Integration tests import the application directly and use Supertest to exercise HTTP routes without starting the production listener.

## Reasoning

Application configuration and process startup are different responsibilities.

The Express application describes how requests are handled. The server entry point describes how that application is exposed as a running network process.

Keeping those concerns separate makes the application reusable and makes HTTP integration tests independent of a manually started server.

## Alternatives Considered

### Start the listener inside the application module

Rejected because importing the app would have the side effect of opening a port, complicating tests and reuse.

### Duplicate an Express app for tests

Rejected because tests should exercise the same configured application used by the runtime, rather than a parallel test-only configuration.

## Consequences

### Positive

- The Express application can be imported without starting a listener.
- Integration tests exercise the real route registration and middleware.
- Runtime startup has a clear, dedicated entry point.
- The application can be composed into other runtime environments later.

### Trade-offs

- The backend has two entry-point files instead of one.
- Developers must keep application configuration in `app.ts` and listener startup in `server.ts`.

## Validation

The backend integration tests import the Express application and use Supertest. The development server is started separately through `server.ts` using the `dev` script.

## Evidence in the repository

- `server/src/app.ts`
- `server/src/server.ts`
- `server/tests/integration/evidence.test.ts`
- `server/tests/integration/sources.test.ts`
- `server/tests/integration/sourceUrl.test.ts`
- `docs/development/backend-foundation.md`
- `docs/architecture/backend-architecture.md`
