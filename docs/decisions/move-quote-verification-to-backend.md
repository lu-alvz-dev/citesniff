# Move Quote Verification to the Backend

- **Status:** Accepted
- **Decision date:** 2026-10-08
- **Scope:** Application/domain architecture

## Context

CiteSniff initially implemented quotation verification in the React client. The function checked whether a proposed quotation appeared in supplied source text and whether it met the five-to-fifty-word requirement.

As the Express backend became operational, keeping this rule in the browser created an ownership problem: verification is a core application rule, not a user-interface responsibility. The backend needed to provide a single place for that rule to be applied and exposed through an API.

## Decision

Move `verifyQuote` and its unit tests from the client to the backend.

The implementation now lives in:

```text
server/src/domain/analysis/verifyQuote.ts
server/tests/unit/analysis/verifyQuote.test.ts
```

The frontend implementation and its corresponding tests were removed.

The backend exposes the rule through `POST /api/evidence/verify`. The route validates the request and delegates the actual verification to the domain function.

## Reasoning

- Quote verification is a business/domain rule and should not be coupled to React.
- The backend is the application boundary that receives source text and verification requests.
- Keeping the rule in a domain module allows it to be tested without starting Express.
- The HTTP route can remain responsible for request validation and response formatting while the domain function owns the verification rule.

## Alternatives Considered

### Keep verification in the frontend

Rejected because it would leave a core rule owned by the presentation layer and would not establish a backend verification capability.

### Duplicate verification in both client and server

Rejected because duplicated rules can drift and produce inconsistent results.

## Consequences

### Positive

- The backend owns the verification rule.
- Domain logic can be tested independently from HTTP.
- The frontend no longer contains a duplicate verification implementation.
- The API can expose verification to any compatible client.

### Trade-offs

- The client must call the backend to use the verification capability.
- The route and domain module introduce a request boundary that must be validated.

## Validation

The migration was followed by four passing backend unit tests covering exact matches, missing quotations, and the five-to-fifty-word limits. The frontend lint and production build also completed successfully after the obsolete test configuration was removed.

## Evidence in the repository

- `docs/development/evidence-verification-migration.md`
- `server/src/domain/analysis/verifyQuote.ts`
- `server/src/routes/evidence.ts`
- `server/tests/unit/analysis/verifyQuote.test.ts`
