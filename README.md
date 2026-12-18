# CiteSniff

> **Follow the evidence.**

CiteSniff is an evidence-first research assistant in development, intended to help users find verifiable supporting evidence for academic writing. Its planned workflow is to analyze user-provided text, locate relevant passages in supplied sources, verify quotations against the original material, and prepare APA 7 citation information. The current implementation focuses on PDF ingestion, text extraction, and quotation verification.

The central principle of CiteSniff is simple:

> **Evidence must come from the source before a citation can be generated.**

---

## Problem

Students, researchers, educators, and writers often need to support statements in their academic writing with reliable sources.

Finding appropriate evidence manually can be time-consuming, especially when the source is a long PDF or a complex website.

AI tools can make this process faster, but they introduce an important risk: hallucinated evidence.

An AI model may generate a plausible quotation, author, publication year, or page number that does not actually exist in the provided source.

CiteSniff is designed to address this problem by making source traceability a core architectural requirement.

---

## Solution

The intended evidence-first workflow is:

```text
User Text
    ↓
Claim and Concept Detection
    ↓
Source Processing
    ↓
Evidence Retrieval
    ↓
Candidate Evidence
    ↓
Evidence Verification
    ↓
Exact Quotation
    ↓
APA 7 Citation
    ↓
APA 7 Reference
```

If reliable evidence cannot be verified, CiteSniff should return a clear indication that sufficient evidence was not found instead of generating an unsupported quotation or citation.

---

## Core Principle

CiteSniff must never present generated text as source evidence unless that evidence can be traced back to the provided source.

For quotations, the system must verify that the selected quotation exists in the original source.

The initial quotation requirements are:

- Minimum length: 5 words.
- Maximum length: 50 words.
- The quotation must exist in the provided source.
- The quotation must preserve the original wording.
- PDF quotations should include the source page when available.
- Website evidence should include the source URL.

---

## Initial Features

### Implemented

- PDF file upload and text extraction.
- PDF retrieval from a user-provided HTTP or HTTPS URL.
- PDF page-number preservation and basic text reconstruction.
- Exact quotation verification against supplied source text.
- Quote length validation (5–50 words).
- Backend health-check and HTTP API endpoints.

### Planned

- General website content extraction (HTML pages).
- Claim detection and semantic evidence retrieval.
- Evidence ranking and source traceability across the complete workflow.
- APA 7 parenthetical citations and bibliographic references.
- End-to-end analysis interface.

## Technology Stack

### Frontend

- React
- Vite
- TypeScript
- ESLint
- Prettier
- Vitest tooling (configured; no dedicated frontend test suite yet)

### Backend

- Node.js 20 or later
- Express 5
- TypeScript
- tsx
- Zod
- Multer
- Vitest
- Supertest
- ESLint
- Prettier

### Source Processing

- pdfjs-dist for PDF text extraction.
- undici and ipaddr.js for controlled PDF downloads from URLs.

### Planned Technologies

- Mozilla Readability and Cheerio for general website extraction.
- PostgreSQL and pgvector.
- Embeddings and semantic retrieval.
- AI provider integration and APA 7 generation.

## Architecture

CiteSniff currently has a React client and an Express API. The backend contains HTTP routes, input schemas, domain-level quotation verification, and source-processing services. PostgreSQL, vector search, and the full application workflow are not implemented yet.

```text
Client (React + TypeScript)
          │
          │ HTTP
          ▼
Express API
  ├── Health route
  ├── Source routes
  └── Evidence verification route
          │
          ├── Source-processing services
          │     ├── PDF download
          │     └── PDF text extraction
          │
          └── Analysis domain
                ├── Text normalization
                └── Quote verification
```

The HTTP application configuration is separated from server startup so that routes can be tested without opening a network listener.

## Project Structure

```text
client/
└── src/
    ├── App.tsx
    ├── index.css
    └── main.tsx

server/
├── src/
│   ├── domain/analysis/
│   │   ├── normalizeText.ts
│   │   └── verifyQuote.ts
│   ├── routes/
│   │   ├── evidence.ts
│   │   ├── health.ts
│   │   └── sources.ts
│   ├── schemas/sourceUrl.ts
│   ├── services/sourceProcessing/
│   │   ├── downloadPdfFromUrl.ts
│   │   └── extractPdfText.ts
│   ├── app.ts
│   └── server.ts
└── tests/
    ├── fixtures/
    ├── integration/
    └── unit/
```

Build output such as `server/dist/` is generated and is not part of the source architecture.

## Development

### Requirements

- Node.js 20 or later
- npm
- Git

### Installation

Clone the repository:

```bash
git clone <repository-url>
cd CiteSniff
```

CiteSniff is organized as two independent applications. Each application manages its own dependencies and development scripts.

Install frontend dependencies:

```bash
cd client
npm install
```

Install backend dependencies:

```bash
cd ../server
npm install
```

### Frontend Development

Available Frontend development commands currently include:

```bash
npm run dev
npm run build
npm run lint
npm run format
npm run format:check
npm run test
```

### Backend Development

Available Backend development commands currently include:

```bash
npm run dev
npm run build
npm run start
npm run lint
npm run format
npm run test
npm run test:watch
```

The backend development server runs with **tsx** and starts the Express application from **server/src/server.ts**.

## API

The backend currently exposes these endpoints:

| Method | Endpoint               | Purpose                                                                                                                   |
| ------ | ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `GET`  | `/health`              | Backend health check.                                                                                                     |
| `POST` | `/api/sources/pdf`     | Upload a PDF as multipart form data using the `file` field (maximum 10 MB) and extract page text.                         |
| `POST` | `/api/sources/url`     | Download a PDF from an HTTP or HTTPS URL and extract page text. This endpoint does not yet extract general HTML webpages. |
| `POST` | `/api/evidence/verify` | Verify that a 5–50-word quotation occurs in the supplied source text.                                                     |

Successful PDF processing returns the page count and an array of page numbers with extracted text. The verification endpoint returns a `verified` boolean. See the backend source and tests for request validation and error responses.

---

## Testing

The backend uses Vitest for unit and integration tests, with Supertest for HTTP endpoint testing. The test suite covers quotation verification, PDF extraction, PDF URL download behavior, and the source and evidence API routes.

Run the backend tests:

```bash
cd server
npm run test
```

Run tests in watch mode:

```bash
npm run test:watch
```

The frontend currently has no dedicated test cases. Its validation commands are:

```bash
cd client
npm run lint
npm run build
```

Both applications use ESLint and Prettier. Each application manages its own dependencies and scripts. Run commands from the corresponding `client/` or `server/` directory.

## Documentation

Project documentation is organized by responsibility.

### Product

Contains the problem definition, requirements, challenges, and roadmap.

### Architecture Documentation

Contains system architecture, data flow, and application architecture documentation.

### Decisions

Contains Architecture Decision Records (ADRs) explaining important technical choices.

### Development Documentation

Contains the engineering journal documenting the implementation process, challenges, solutions, testing, and lessons learned.

---

## Engineering Principles

CiteSniff is developed around the following principles:

1. **Evidence before generation.**
2. **Separation of responsibilities.**
3. **Reusable components and services.**
4. **Explicit validation.**
5. **Testable business logic.**
6. **Traceable sources.**
7. **Secure handling of user input.**
8. **Meaningful Git history.**
9. **Documented technical decisions.**
10. **Incremental development.**

---

## Project Status

CiteSniff is under active development. The current implementation provides a minimal React client and a working Express backend with PDF ingestion, PDF text extraction, and quotation verification endpoints.

The full evidence-retrieval workflow, general website extraction, persistent storage, and APA 7 generation are not yet implemented.

## Roadmap

### Foundation

- [x] Repository and frontend initialization
- [x] Frontend and backend development tooling
- [x] Express backend foundation and health endpoint
- [x] Backend unit and integration testing
- [x] Evidence verification in the backend

### Source Processing Milestones

- [x] PDF file upload
- [x] PDF text extraction
- [x] PDF page preservation and text reconstruction
- [x] PDF download from a URL with input and download safeguards
- [ ] General website (HTML) extraction
- [ ] Source metadata extraction

### Evidence Retrieval

- [ ] Claim detection
- [ ] Text chunking
- [ ] Embeddings and vector search
- [ ] Candidate retrieval and evidence ranking

### Verification and APA 7

- [x] Exact quotation verification
- [x] Quote length validation
- [ ] End-to-end source traceability and evidence confidence
- [ ] Parenthetical citation generation
- [ ] Bibliographic reference generation

### Application and Production

- [ ] Complete user interface and analysis workflow
- [ ] Database persistence
- [ ] Authentication
- [ ] Background processing
- [ ] Observability, deployment, and production hardening

## License

This project is licensed under the MIT License.

---

## Creator

Luis Alvarez
