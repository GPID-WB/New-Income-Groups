---
date: 2026-08-02
title: "Preserve provenance across converted literature reviews"
category: "reproducibility"
task-type: "Writing"
language: "both"
tags: [provenance, literature-review, evidence-traceability, reproducibility, verification]
root-cause: "Verification status, derived-file locators, synthesis claims, and conversion-environment metadata were recorded without a single aligned evidence model."
severity: "P0"
plan: ".cg-docs/plans/2026-08-02-evidence-first-literature-review-plan.md"
reviewed-in: ".cg-docs/reviews/2026-08-02-literature-review-provenance-audit.md"
---

# Preserve Provenance Across Converted Literature Reviews

## Problem

A literature review built from PDFs and DOCX files used converted Markdown as a searchable evidence layer, but the initial artifact set overstated what had been verified. PDF-backed claims were labeled `verified` even though their locators were only mutable line numbers in derived Markdown and authoritative page mapping was still pending. The synthesis also introduced cross-source conclusions without separate claim records, while the conversion command depended on a host-specific Python path and lacked a versioned environment specification.

## Root Cause

The workflow treated source evidence, derived transcription, verification status, synthesis interpretation, and toolchain metadata as parallel notes instead of one connected provenance model. As a result, a spot-checked quote could look citation-ready, and a project interpretation could look like a directly sourced claim.

## Solution

Use the following evidence structure:

1. Keep original files authoritative and assign stable source IDs.
2. Record original paths, converted paths, hashes, conversion metadata, and verification status in the inventory and provenance ledger.
3. Add explicit locator types. Treat converted-Markdown line numbers as navigation aids, not authoritative page citations.
4. Use conservative statuses:
   - `partial`: the quote anchor was checked in derived text, but original-page mapping is pending.
   - `exact-with-markup`: the wording was manually reconciled against the authoritative source, with formatting normalization only.
   - `synthesis-traceable`: an interpretation is explicitly linked to upstream claim IDs.
5. Give cross-source synthesis statements their own claim IDs and record `upstream_claims`.
6. Label project recommendations as interpretation rather than direct source evidence.
7. Pin the conversion environment in a repository file and invoke it portably:

```text
python -m venv .venv-markitdown
python -m pip install -r .cg-docs/research/evidence/markitdown-requirements.txt
python -m markitdown <input> > <output>
```

8. Record failed or recovered conversions, including the manual basis for accepting a final transcription.
9. Keep excluded local artifacts out of substantive summaries, but preserve metadata-only records when the raw artifact is intentionally not version-controlled.
10. Make comparison matrices implement the promised schema explicitly: concepts, indicators, thresholds, methods, design criteria, and pathway relevance.

## Why It Works

This separates four different questions that are often conflated:

- Can a reader find the text in the derived transcription?
- Can the text be traced to the authoritative original?
- Is a statement a source claim or a project interpretation?
- Can another researcher recreate the conversion environment?

The distinction prevents silent overclaiming. It also makes uncertainty visible at the point where a reader uses a claim, rather than burying it in a final QA note. Stable source IDs and explicit upstream claim links preserve the reasoning path when the manuscript changes.

## When To Use

Use this pattern when:

- a review ingests PDFs, DOCX files, OCR output, or other converted documents;
- exact quotations or sentence-level claim traceability matter;
- derived text will be searched, summarized, or used to build a manuscript;
- multiple researchers need to audit or extend the corpus; or
- the conversion environment must be reproducible across machines.

## When NOT To Use

Do not treat converted Markdown line numbers as publication-grade citations when page mapping to the original is incomplete. Do not label OCR or converter output `exact-with-markup` solely because the output is readable. Do not use `synthesis-traceable` to imply that an interpretation is a quotation; it records an explicit reasoning link, not direct source wording.

This pattern is also not a substitute for substantive source appraisal. A perfectly documented locator does not make an unpublished or weakly authoritative source equivalent to peer-reviewed literature; source authority should remain explicit in the ledger and manuscript.

## References

- [Evidence-first literature review plan](../../plans/2026-08-02-evidence-first-literature-review-plan.md)
- [Literature review provenance audit](../../reviews/2026-08-02-literature-review-provenance-audit.md)
- [Claim-evidence matrix](../../research/evidence/claim-evidence-matrix.yaml)
- [Conversion toolchain](../../research/evidence/conversion-toolchain.md)
- [Verification log](../../research/evidence/verification-log.md)
