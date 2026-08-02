---
title: "Research Documentation"
project: "New-Income-Groups"
created: "2026-08-02"
---

# Research Documentation

This folder contains the research records and derived outputs for the New-Income-Groups project. It is organized so that a reader can move from the original source material to the evidence used in the literature review and then to the resulting synthesis.

## Structure

```text
.cg-docs/research/
├── README.md
├── evidence/
│   ├── converted/             Derived Markdown transcriptions of sources
│   ├── excluded-artifact-records/ Metadata records for excluded local artifacts
│   ├── summaries/             One concise summary per substantive source
│   ├── markitdown-requirements.txt Pinned conversion environment spec
│   ├── resource-inventory.json Source inventory, hashes, and conversion metadata
│   ├── provenance-ledger.yaml Source authority and provenance rules
│   ├── claim-evidence-matrix.yaml Claim IDs mapped to quote anchors and locators
│   ├── resource-comparison-matrix.md Cross-source comparison
│   ├── conversion-toolchain.md Conversion and OCR policy
│   ├── verification-log.md    Conversion and verification status
│   ├── qa-checklist.md        QA checks and residual risks
│   └── excluded-artifacts.md  Excluded links and email records
├── manuscript/                Literature-review synthesis and drafts
├── scoping/                   Approved research scope and boundaries
└── normative-decisions/       Resolved choices about framing and interpretation
```

## Where To Look

- **Original sources:** [resources/](../../resources/) is authoritative. It contains the PDFs and DOCX files used for the review. Do not treat converted Markdown as a replacement for the originals.
- **Source inventory:** [resource-inventory.json](evidence/resource-inventory.json) records the substantive corpus, file hashes, source paths, and processing metadata.
- **Converted text:** [evidence/converted/](evidence/converted/) contains derived Markdown transcriptions used for searching and indexing.
- **Source summaries:** [evidence/summaries/](evidence/summaries/) contains the concise, source-specific summaries.
- **Provenance:** [provenance-ledger.yaml](evidence/provenance-ledger.yaml) defines source authority and handling rules. [claim-evidence-matrix.yaml](evidence/claim-evidence-matrix.yaml) maps review claims to exact quote anchors and locators. For PDF-backed claims, the current locators point to converted-Markdown lines rather than authoritative source pages.
- **Cross-source analysis:** [resource-comparison-matrix.md](evidence/resource-comparison-matrix.md) compares the sources by purpose, concepts, measures, and relevance to alternative income-group approaches.
- **Quality assurance:** [verification-log.md](evidence/verification-log.md) records conversion and verification status. [qa-checklist.md](evidence/qa-checklist.md) records completed checks and remaining risks.
- **Synthesis:** [manuscript/beyond-gdp-literature-review.md](manuscript/beyond-gdp-literature-review.md) is the consolidated literature-review draft.
- **Scope:** [scoping/beyond-gdp-literature-review.md](scoping/beyond-gdp-literature-review.md) records the approved review scope.
- **Normative choices:** [normative-decisions/beyond-gdp-literature-review.md](normative-decisions/beyond-gdp-literature-review.md) records resolved framing and interpretation decisions.

## Evidence Path

Use this sequence when checking a claim or extending the review:

1. Start with the source file in [resources/](../../resources/).
2. Use [resource-inventory.json](evidence/resource-inventory.json) to identify its source ID and processing record.
3. Read the corresponding file in [evidence/converted/](evidence/converted/) for searchable text.
4. Check [claim-evidence-matrix.yaml](evidence/claim-evidence-matrix.yaml) for claim-level quote anchors and locators. For PDF-backed claims, treat those locators as derived-Markdown navigation aids until page mapping is complete.
5. Read the corresponding source summary in [evidence/summaries/](evidence/summaries/).
6. Use [resource-comparison-matrix.md](evidence/resource-comparison-matrix.md) for source-level cross-source comparison and [the manuscript](manuscript/beyond-gdp-literature-review.md) for synthesis claims.
7. Consult the verification and QA records before treating a transcription or claim as fully verified.

## Scope And Caveats

The `.webloc` and `.eml` files in `resources/` are catalogued as excluded artifacts rather than substantive literature sources; see [excluded-artifacts.md](evidence/excluded-artifacts.md). The raw `.eml` attachment remains a local excluded artifact, while the repository carries a metadata record at [income-groups-email.md](evidence/excluded-artifact-records/income-groups-email.md) so the corpus boundary remains reproducible. The original files remain the authority for quotations. PDF conversions have a documented residual risk because page-level word-for-word verification is incomplete for sources marked partial; see [verification-log.md](evidence/verification-log.md) and [qa-checklist.md](evidence/qa-checklist.md).

Related workflow records are stored outside this folder: plans are in `.cg-docs/plans/`, execution reports are in `.cg-docs/work-reports/`, and handoff metadata is in `.cg-docs/active-state/`.