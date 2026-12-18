# Support PDF Upload and URL Ingestion Through a Shared Extraction Service

- **Status:** Accepted
- **Decision dates:** 2026-10-19 and 2026-10-31
- **Scope:** Source-ingestion API

## Context

CiteSniff needs to process PDFs supplied in two ways: users may upload a local PDF file or provide a public URL.

These inputs arrive through different HTTP mechanisms. File uploads use multipart form data, while URL submissions use JSON. However, both input paths need to produce the same downstream representation: extracted text grouped by original PDF page.

The application also needs bounded request sizes and consistent responses without duplicating PDF extraction logic.

## Decision

Expose two source-ingestion endpoints:

```text
POST /api/sources/pdf
POST /api/sources/url
```

The upload endpoint uses Multer memory storage, accepts one file, and enforces a 10 MiB upload limit. It checks the `%PDF-` signature before passing the bytes to `extractPdfText`.

The URL endpoint validates the JSON body with `sourceUrlSchema`, downloads the PDF through `downloadPdfFromUrl`, and then passes the downloaded bytes to the same `extractPdfText` service.

Both endpoints return a page count and page-oriented extracted text. The URL endpoint also returns the submitted source URL.

## Reasoning

The transport-specific work belongs at the HTTP boundary:

- Multer receives multipart file data.
- Zod validates the URL request shape.
- The downloader handles remote network access and its security controls.

PDF text extraction is common processing logic and therefore remains in one service. Reusing it means both input paths follow the same page-preservation and text-reconstruction behavior.

A shared extraction service also makes it possible to test upload and URL request handling separately from the PDF parsing implementation.

## Alternatives Considered

### Implement separate extraction logic for uploads and URLs

Rejected because it would duplicate PDF parsing and could cause the two source paths to return different text or page structures.

### Store uploaded files on disk before processing

Not selected for the current implementation. The current upload route uses in-memory storage with a strict 10 MiB file-size limit. A persistent or temporary-file strategy can be considered if processing requirements grow.

### Accept arbitrary remote URLs as generic website sources

Not implemented by these endpoints. The current URL endpoint is specifically a PDF downloader and extractor, not a general website-content ingestion workflow.

## Consequences

### Positive

- Both source-input methods converge on one PDF extraction implementation.
- Page-oriented output is consistent regardless of input method.
- Upload and URL handling can be tested at the HTTP integration level.
- The current file and download size limits bound the input payload.

### Trade-offs and limitations

- In-memory upload handling consumes application memory while the file is being processed.
- Both endpoints currently perform extraction within the HTTP request lifecycle.
- The URL endpoint supports PDFs, not arbitrary web pages.
- The current implementation returns extracted pages directly; it does not yet persist sources or extracted text.

## Validation

Integration tests cover successful PDF uploads, missing files, invalid PDF signatures, oversized uploads, successful URL processing, URL validation, download failures, and extraction failures. Unit tests cover the shared PDF extraction service.

## Evidence in the repository

- `server/src/routes/sources.ts`
- `server/src/schemas/sourceUrl.ts`
- `server/src/services/sourceProcessing/downloadPdfFromUrl.ts`
- `server/src/services/sourceProcessing/extractPdfText.ts`
- `server/tests/integration/sources.test.ts`
- `server/tests/integration/sourceUrl.test.ts`
