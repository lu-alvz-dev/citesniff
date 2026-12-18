# Preserve PDF Page Boundaries and Reconstruct Extracted Text

- **Status:** Accepted
- **Decision date:** 2026-10-10; extraction refinements through 2026-10-17
- **Scope:** PDF source-processing architecture

## Context

CiteSniff needs to return evidence that can be traced to its original PDF location. Extracting an entire document into one undifferentiated string would lose the relationship between a passage and its page.

PDF text extraction also does not necessarily return complete sentences as clean strings. A PDF may represent a visible line as several positioned text fragments. Simply joining those fragments with spaces can insert spaces inside words or lose meaningful line breaks.

## Decision

Use `pdfjs-dist` to process the PDF one page at a time and return a structured array of page results.

Each result has this shape:

```ts
interface ExtractedPdfPage {
  pageNumber: number;
  text: string;
}
```

The extraction service also uses `reconstructPdfText` to rebuild readable text from PDF text items. Reconstruction considers the fragments' horizontal and vertical positions, their dimensions, existing whitespace, and line-ending information.

The PDF loading task is destroyed in a `finally` block after extraction.

## Reasoning

Page boundaries are part of the evidence provenance. Keeping `pageNumber` alongside each page's extracted text allows later retrieval and verification steps to retain the source location.

Text reconstruction is needed because PDF text items are positioned visual fragments, not necessarily words or lines in the order and spacing a reader sees them. Using the geometry helps distinguish a real gap between words from adjacent fragments that form one word.

## Alternatives Considered

### Flatten the whole PDF into one string

Rejected because it would discard page-level location information needed for traceable quotations.

### Join every PDF text item with a space

Rejected because it can introduce false spaces inside words and does not preserve line boundaries accurately.

### Return raw PDF.js text items to every caller

Not selected for the current API. The extraction service returns a simpler page-oriented structure while using PDF.js positioning internally for reconstruction.

## Consequences

### Positive

- Extracted text remains associated with its original PDF page number.
- Downstream code receives a consistent page-oriented data structure.
- Text reconstruction handles common fragment-spacing and line-break cases.
- PDF processing remains independent of Express and can be unit tested.

### Trade-offs and limitations

- PDF layout reconstruction is heuristic; complex columns, tables, scanned pages, and unusual reading orders may require additional handling.
- Text extraction does not itself perform OCR.
- The current result preserves page numbers but does not yet provide character-level coordinates or bounding boxes for each quotation.

## Validation

The PDF fixture contains two pages, and tests verify that both page numbers and page text are preserved. Additional tests verify that reconstruction does not split a word, inserts a space when fragments are separated by a gap, preserves line breaks, and rejects invalid PDF data.

## Evidence in the repository

- `server/src/services/sourceProcessing/extractPdfText.ts`
- `server/tests/unit/sourceProcessing/extractPdfText.test.ts`
- `server/tests/fixtures/sample.pdf`
