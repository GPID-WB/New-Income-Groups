---
created: 2026-08-02
study: beyond-gdp-literature-review
---

# QA Checklist

## Corpus and inventory

- [x] All 11 files in `resources/` inventoried.
- [x] 9 substantive sources (8 PDF, 1 DOCX) marked for conversion and summary.
- [x] 2 artifacts (`.webloc`, `.eml`) marked excluded by explicit user decision.

## Conversion and verification

- [x] All 9 substantive sources converted to Markdown.
- [x] Converter version recorded (`markitdown 0.1.7`).
- [x] Source hashes recorded in provenance ledger.
- [ ] Full page-level word-for-word verification complete for all PDFs.
- [x] Manual quote-anchor verification completed for all mapped claims.

## Evidence and claims

- [x] Provenance ledger populated for S001-S009.
- [x] Claim-evidence matrix populated at sentence-level claim granularity.
- [x] Each claim contains source ID, locator, and verbatim quote.
- [x] No excluded artifact appears in claim evidence.

## Outputs

- [x] Per-source summaries created for all 9 substantive sources.
- [x] Resource comparison matrix created.
- [x] Consolidated synthesis drafted in manuscript folder.

## Open risks

1. PDF page-marker fidelity is incomplete in converter output, so full-document exactness
   remains partial pending page-by-page manual audit.
2. Some converted files contain spacing/line-break artifacts from PDF extraction that can
   affect locator granularity.
3. Before publication-grade citation, run a full verifier pass against original PDFs to assign
   `exact`/`exact-with-markup` status where justified.
