# Normalize Whitespace Before Exact Quote Verification

- **Status:** Accepted
- **Decision date:** 2026-10-14
- **Scope:** Evidence verification domain logic

## Context

The first version of `verifyQuote` used a direct string-inclusion check. That approach treated all character differences as meaningful, including differences caused only by whitespace.

Extracted document text can contain line breaks, repeated spaces, or other whitespace variations. A quotation copied from a PDF may therefore contain the same words as the extracted source but fail a literal comparison because the whitespace layout differs.

At the same time, CiteSniff must not silently change the quotation's wording or ignore meaningful punctuation differences.

## Decision

Normalize whitespace in both the source text and the proposed quotation before checking exact inclusion.

The shared `normalizeText` function:

- Replaces consecutive whitespace characters with one ordinary space.
- Trims leading and trailing whitespace.

`verifyQuote` then:

1. Normalizes the source and quotation.
2. Counts words in the normalized quotation.
3. Rejects quotations shorter than five or longer than fifty words.
4. Checks whether the normalized quotation is included in the normalized source.

Punctuation is not normalized or ignored.

## Reasoning

Whitespace is a formatting variation that can arise during text extraction. Treating it as significant would create false negatives even when the wording is otherwise identical.

Punctuation, however, is part of the source wording. Ignoring punctuation differences would weaken the meaning of an exact-quotation check.

This decision deliberately makes verification tolerant of whitespace layout while remaining strict about the actual text.

## Alternatives Considered

### Compare the raw strings

Rejected because line breaks and repeated spaces can make a genuine quotation fail verification.

### Normalize punctuation as well

Rejected because the current requirement is exact wording, and punctuation changes should not be silently accepted.

### Use semantic similarity

Not selected for this verification step. Semantic matching may help find candidate passages in a future retrieval workflow, but it cannot establish that a returned quotation exists verbatim in the source.

## Consequences

### Positive

- Whitespace-only differences no longer cause false negatives.
- The same normalization function can be reused by domain logic.
- Punctuation differences remain detectable.
- Verification remains deterministic and independent of an AI model.

### Limitations

- This is still a normalized substring check, not semantic retrieval.
- It does not prove that the source itself is authoritative or that bibliographic metadata is correct.
- It does not yet handle every possible PDF extraction artifact, such as discretionary hyphens or OCR errors.

## Validation

Unit tests cover whitespace differences, exact quotation inclusion, missing quotations, word-count boundaries, and punctuation differences.

## Evidence in the repository

- `server/src/domain/analysis/normalizeText.ts`
- `server/src/domain/analysis/verifyQuote.ts`
- `server/tests/unit/analysis/verifyQuote.test.ts`
