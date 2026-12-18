# Download PDFs from User-Provided URLs with Network-Level Validation

- **Status:** Accepted
- **Decision date:** 2026-10-30
- **Scope:** Source ingestion and server-side request security

## Context

CiteSniff needs to accept public PDF URLs as source input. Fetching a user-provided URL from the backend creates a security boundary: a URL can point to a private network address, a loopback service, or redirect to an unsafe destination.

Checking only the URL string is insufficient. A hostname can resolve to an unsafe IP address, and redirects can change the final destination after the original URL has been validated.

The downloader also needs predictable resource limits and a way to distinguish expected download failures from unexpected errors.

## Decision

Implement URL downloading in a dedicated `downloadPdfFromUrl` service using Node.js DNS utilities, Undici, and `ipaddr.js`.

The service applies these controls:

- Accept only HTTP and HTTPS URLs.
- Reject URLs containing username or password credentials.
- Resolve hostnames and reject destinations that are not public unicast addresses.
- Reject a hostname if any returned DNS address is unsafe.
- Pin the connection to an address that was validated, reducing DNS-rebinding/time-of-check-to-time-of-use risk.
- Disable automatic redirect following and process redirects manually.
- Revalidate every redirect destination before connecting.
- Allow no more than three redirects.
- Apply a 15-second timeout.
- Limit the response body to 10 MiB, checking both declared content length and bytes actually streamed.
- Accept PDF-compatible content types when a content type is provided.
- Verify the downloaded content begins with the `%PDF-` signature.
- Return typed `PdfDownloadError` codes for known failure categories.

The URL schema separately validates HTTP/HTTPS syntax and rejects embedded credentials and unexpected object properties before the downloader is called.

## Reasoning

The downloader is a dedicated service rather than route-level networking code so that destination validation, connection behavior, redirect handling, size limits, and error classification can be tested independently.

Manual redirects are important because each destination is a new network request and must pass the same checks as the original URL.

Connection pinning ensures the HTTP connection uses the address that was checked instead of performing an unrelated second DNS lookup at connection time.

The size and timeout limits bound the resources consumed by a user-controlled request.

## Alternatives Considered

### Trust the submitted URL and use automatic redirects

Rejected because the initial hostname check would not protect against redirects to private or otherwise unsafe destinations.

### Validate only the hostname before fetching

Rejected because DNS resolution can return private or reserved addresses, and the resolved address must be tied to the actual connection.

### Rely only on the Content-Type header

Rejected because response headers are controlled by the remote server. The downloaded bytes are also checked for the PDF signature.

## Consequences

### Positive

- The backend does not intentionally fetch private or reserved network destinations.
- Redirects are subject to the same validation as the initial URL.
- Connection pinning narrows the DNS rebinding window.
- Download size and duration are bounded.
- Download failures have explicit error codes that the route can map to HTTP responses.
- The service can be tested without making real network requests by injecting an Undici dispatcher.

### Trade-offs and limitations

- The downloader adds implementation complexity compared with a basic `fetch(url)`.
- The current service downloads PDFs only; it is not a general-purpose website crawler.
- A 10 MiB limit and 15-second timeout are product constraints that may need to be revisited using real usage data.
- The PDF signature check is a format sanity check, not a complete malware or PDF-content security inspection.

## Validation

Unit tests exercise URL and protocol validation, credential rejection, unsafe addresses, successful downloads, invalid content types and signatures, upstream errors, unsafe redirects, redirect limits, declared and streamed size limits, and timeout/error handling.

The HTTP integration tests mock the downloader and extraction service so route behavior can be validated without external network access.

## Evidence in the repository

- `server/src/services/sourceProcessing/downloadPdfFromUrl.ts`
- `server/src/schemas/sourceUrl.ts`
- `server/tests/unit/sourceProcessing/downloadPdfFromUrl.test.ts`
- `server/tests/integration/sourceUrl.test.ts`
