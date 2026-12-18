# Keep the Backend Architecture Incremental

## Context

CiteSniff will eventually include several backend responsibilities, such as:

- Source processing.
- Evidence retrieval.
- Evidence verification.
- Metadata extraction.
- Citation generation.
- Database access.

Creating all architectural layers before implementing these features could introduce unnecessary complexity.

The backend needs a structure that supports future growth while remaining simple and easy to understand during initial development.

## Decision

Build the backend incrementally.

New architectural layers, modules, and infrastructure will be introduced only when an actual application requirement needs them.

The current backend separates responsibilities into:

```text
server/src/
├── domain/
├── routes/
├── schemas/
├── services/
├── app.ts
└── server.ts
```
