---
date: 2026-08-02
title: "Evidence-First Beyond-GDP Literature Review"
study: beyond-gdp-literature-review
task_type: Writing
status: approved-for-planning
---

# Evidence-First Beyond-GDP Literature Review

## Research question

Which concepts, indicators, threshold arguments, and classification methods in
the project resources can inform a new country development classification beyond
the current World Bank income groups methodology, while preserving relevance to
global coverage, annual updating, and temporal comparability?

The review is intended for the researcher and colleagues and will inform the
research process, colleague consultation, pathway prioritization, indicator
shortlisting, and subsequent empirical design.

## Task type

**Writing**, with an evidence-first provenance workflow. The review enters the
Communicate stage of the research lifecycle, while the Evidence and Verify
stages control source ingestion, claim extraction, and citation integrity.

## Approved approach

Use an evidence-first provenance review:

1. Inventory the eight PDFs and one DOCX in `resources/`; retain the `.webloc`
   and `.eml` as excluded non-source artifacts.
2. Hash each original and record its relative path, source metadata, conversion
   tool and version, ingestion date, and conversion status.
3. Convert each substantive source to Markdown with page markers. Treat the
   original file as authoritative and the Markdown as an indexing artifact.
4. Use OCR when necessary and manually verify the Markdown against the original.
   Mark unresolved passages as uncertain and exclude them from verified claims.
5. Extract sentence-level substantive claims before composing prose. Give each
   claim a stable ID, exact supporting quote, and locator in the relevant
   transcription.
6. Compose succinct per-source summaries only from verified claims, foregrounding
   source limitations alongside the claims they qualify.
7. Produce a 2-4 page consolidated synthesis with a compact matrix covering
   concepts, indicators, thresholds, methods, coverage, update frequency,
   comparability, and relevance to the two project pathways.

## Why this approach

This workflow makes the requested word-for-word transcription and claim-level
traceability prerequisites for composition rather than post-hoc checks. It
reduces the risk of unsupported synthesis, keeps the original documents as the
authority, and creates reusable evidence artifacts for later methodology and
classification decisions.

## Key assumptions and threats to validity

- The original files are the authoritative versions and contain enough visual
  information to resolve OCR ambiguities. Threat: image-only pages, damaged
  scans, tables, multi-column layouts, or inaccessible text may prevent exact
  recovery.
- Page markers and locators can be made stable in the Markdown artifacts.
  Threat: conversion tools may reorder columns, omit footnotes, or merge page
  content.
- The selected resources are relevant enough to support the initial review.
  Threat: the folder may not yet contain all essential literature, so the
  synthesis must not be presented as a comprehensive systematic review.
- Source claims can be separated from the review's interpretation. Threat:
  concise summaries may still overstate conceptual or empirical implications;
  interpretations must be labeled and tied to source evidence.
- Global coverage, annual updating, and temporal comparability are suitable
  cross-resource criteria. Threat: these criteria may privilege operationally
  convenient indicators over substantively important but sparse measures.

## Alternative approaches considered

### Rapid narrative review

This would be faster, but it would make claim verification a retrofit and would
provide weaker assurance that every substantive summary sentence is supported.

### Structured scoping review

This would provide a more formal coding framework and comparison table, but it
would add process overhead beyond the immediate colleague-consultation goal.
The approved workflow adopts its compact comparison matrix without turning the
exercise into a full systematic review.

## Decision boundaries

- Use the World Bank income groups as the primary comparison baseline.
- Use neutral descriptive language about classification changes; discuss
  distributional implications only where supported by the source.
- Place limitations alongside relevant claims and summarize cross-cutting
  limitations in the synthesis where useful.
- Do not treat OCR output as exact until manually checked against the original.
- Do not produce substantive summaries for the `.webloc` or `.eml` artifacts.

## Next steps

1. Create the evidence directory structure and resource inventory.
2. Install or invoke a pinned `markitdown` environment and record its version.
3. Convert the nine substantive resources, preserving originals and logging
   conversion exceptions.
4. Verify transcriptions and create the provenance ledger and claim-evidence
   matrix.
5. Draft per-resource summaries and the consolidated comparison matrix.
6. Run a provenance audit before sharing the review.