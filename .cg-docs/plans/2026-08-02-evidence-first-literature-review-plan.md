---
date: 2026-08-02
title: "Evidence-First Literature Review Plan"
status: completed
completed-date: 2026-08-02
completed-phases: [1, 2, 3, 4]
current-phase: 4
scope: "Standard"
task-type: "Writing"
brainstorm: ".cg-docs/brainstorms/2026-08-02-beyond-gdp-literature-review.md"
language: "R"
estimated-effort: "large"
phases: 4
tags: [research, writing, literature-review, provenance]
---

# Evidence-First Literature Review Plan

## Research Context

- **Task type:** Writing, specifically a provenance-preserving literature
  review for the beyond-GDP classification project.
- **Approved scope:** Eight PDFs and one DOCX in `resources/` will be
  transcribed to Markdown, verified against the originals, summarized, and
  synthesized for colleague consultation and research design.
- **Comparison baseline:** The World Bank income groups are the primary
  baseline for relevance assessment and narrative interpretation.
- **Codebase pattern:** The current repository is documentation-first. Existing
  artifacts use kebab-case file names, YAML frontmatter with dates and status,
  and relative paths under `.cg-docs/`.
- **Implementation surface:** No existing analytical code, specification memos,
  or seed conventions were found. The plan therefore creates the evidence
  workflow from scratch and treats seed and specification logging as conditional
  safeguards if code with randomness or estimation is later introduced.
- **Module signal:** `compound-gpid.local.md` does not expose a `modules:`
  field, but the approved brainstorm and existing `.cg-docs/research/`
  structure provide sufficient evidence that the research workflow is active.

## Phase 1: Corpus Setup and Inventory

### Step 1. Create the evidence directory structure and corpus inventory

- **Files:**
  - `.cg-docs/research/evidence/provenance-ledger.yaml`
  - `.cg-docs/research/evidence/claim-evidence-matrix.yaml`
  - `.cg-docs/research/evidence/converted/`
  - `.cg-docs/research/evidence/summaries/`
  - `.cg-docs/research/evidence/resource-inventory.json`
  - `.cg-docs/research/evidence/excluded-artifacts.md`
- **Details:** Create the evidence workspace, enumerate all files in
  `resources/`, assign source IDs to the eight PDFs and one DOCX, and record
  the `.webloc` and `.eml` as excluded non-source artifacts. Record relative
  paths, file type, intended processing status, and placeholders for hashes,
  metadata, and verification status.
- **Test Scenarios:**
  - Every file in `resources/` appears exactly once in the inventory.
  - The excluded artifacts are listed separately and not assigned summary work.
  - All recorded paths are relative to the repository root.
- **Acceptance criteria:** The evidence directory exists, the inventory covers
  all eleven files in `resources/`, and the nine substantive sources are clearly
  distinguished from excluded artifacts.

### Step 2. Pin and document the conversion toolchain

- **Files:**
  - `.cg-docs/research/evidence/conversion-toolchain.md`
  - `.cg-docs/research/evidence/resource-inventory.json`
- **Details:** Install or invoke a pinned `markitdown` environment, record the
  exact package version and invocation method, and define fallback rules for OCR
  and manual verification. The toolchain note should explain how page markers,
  OCR exceptions, and manual checks will be handled without altering source
  wording.
- **Test Scenarios:**
  - The documented command resolves in the local environment.
  - The recorded package or tool version can be retrieved programmatically.
  - The fallback path for OCR-only or damaged pages is documented.
- **Acceptance criteria:** A reproducible conversion command and version record
  exist, and the workflow for OCR and manual verification is explicit.

## Phase 2: Conversion and Verification

### Step 3. Convert the nine substantive resources to Markdown with page markers

- **Files:**
  - `.cg-docs/research/evidence/converted/*.md`
  - `.cg-docs/research/evidence/resource-inventory.json`
- **Details:** Convert each PDF and the DOCX into a Markdown transcription that
  preserves source wording and adds explicit page markers. Normalize layout only
  as needed to make the Markdown readable and traceable. Record per-source
  conversion status, page counts, and any structural issues such as tables,
  multi-column text, or missing glyphs.
- **Test Scenarios:**
  - Each substantive resource has a non-empty Markdown file.
  - Each transcription contains explicit page markers or a justified equivalent.
  - The inventory records conversion success, partial success, or failure.
- **Acceptance criteria:** All nine substantive sources have Markdown outputs,
  each output is linked to its original in the inventory, and structural
  conversion issues are logged.

### Step 4. Verify conversions against originals and resolve OCR uncertainty

- **Files:**
  - `.cg-docs/research/evidence/converted/*.md`
  - `.cg-docs/research/evidence/resource-inventory.json`
  - `.cg-docs/research/evidence/verification-log.md`
- **Details:** Compare each transcription against the original source, using OCR
  only where necessary to recover inaccessible text. Mark unresolved passages
  clearly in the Markdown and verification log. Do not label a source as exact
  until its wording has been checked against the original.
- **Test Scenarios:**
  - Every source receives a verification status of `exact`, `exact-with-markup`,
    `partial`, or `uncertain`.
  - Uncertain passages are explicitly tagged and traceable to source pages.
  - No source marked `exact` has unresolved OCR passages.
- **Acceptance criteria:** Every substantive source has a documented
  verification status, all uncertainties are explicitly marked, and only
  verified passages remain eligible for downstream claims.

## Phase 3: Evidence Mapping and Source Summaries

### Step 5. Populate the provenance ledger and claim-evidence matrix

- **Files:**
  - `.cg-docs/research/evidence/provenance-ledger.yaml`
  - `.cg-docs/research/evidence/claim-evidence-matrix.yaml`
- **Details:** Record source metadata, hashes, original and converted paths,
  conversion tool version, ingestion dates, and verification status in the
  provenance ledger. Then extract sentence-level claims from the verified source
  material, assigning each claim a stable ID, exact supporting quote, locator,
  claim type, and verification status.
- **Test Scenarios:**
  - Every source in the ledger has required fields: `id`, `origin`,
    `original_path`, `converted_path`, `sha256`, and `external_flag`.
  - Every summary-eligible claim has at least one exact quote and a resolvable
    page locator.
  - No claim is marked `verified` if its source passage is tagged uncertain.
- **Acceptance criteria:** The provenance ledger is complete for all nine
  substantive sources, and the claim-evidence matrix supports sentence-level
  auditability for all verified claims.

### Step 6. Draft per-source summaries from verified claims only

- **Files:**
  - `.cg-docs/research/evidence/summaries/*.md`
  - `.cg-docs/research/evidence/claim-evidence-matrix.yaml`
- **Details:** Write one succinct Markdown summary per substantive source,
  targeting roughly 0.5-1 page. Each summary should identify the source's main
  contribution to the project's research question, its relevance to the two
  candidate classification pathways, and any limitations that qualify those
  contributions. Use neutral descriptive language and tie every substantive
  sentence back to verified claims.
- **Test Scenarios:**
  - Each summary sentence with a substantive claim has a matching claim ID in
    the matrix.
  - Each summary explicitly notes source-specific limitations when relevant.
  - No excluded artifact receives a substantive summary.
- **Acceptance criteria:** Nine per-source summaries exist, remain within the
  target length, and contain no unsupported substantive claims.

## Phase 4: Consolidated Synthesis and Quality Assurance

### Step 7. Produce the consolidated literature review and compact comparison matrix

- **Files:**
  - `.cg-docs/research/manuscript/beyond-gdp-literature-review.md`
  - `.cg-docs/research/evidence/resource-comparison-matrix.md`
- **Details:** Write a 2-4 page consolidated synthesis for the researcher and
  colleagues. The review should compare how the resources inform the project's
  two candidate pathways, use the World Bank income groups as the primary
  baseline, and foreground cross-source implications for indicator selection,
  threshold justification, coverage, update frequency, and comparability. Add a
  compact matrix that maps each source to concepts, indicators, thresholds,
  methods, and design-criterion relevance.
- **Test Scenarios:**
  - Every substantive sentence in the synthesis resolves to one or more claims
    in the claim-evidence matrix.
  - The matrix contains one row per substantive source and one column for each
    required design criterion.
  - The synthesis distinguishes source evidence from project interpretation.
- **Acceptance criteria:** The consolidated review is concise, traceable,
  relevant to the project objective, and accompanied by a comparison matrix that
  supports colleague consultation.

### Step 8. Run provenance QA and prepare handoff artifacts

- **Files:**
  - `.cg-docs/research/evidence/provenance-ledger.yaml`
  - `.cg-docs/research/evidence/claim-evidence-matrix.yaml`
  - `.cg-docs/research/manuscript/beyond-gdp-literature-review.md`
  - `.cg-docs/research/evidence/qa-checklist.md`
- **Details:** Perform a final provenance pass to confirm that every summary and
  synthesis claim resolves to verified evidence, that excluded artifacts are not
  treated as sources, and that unresolved OCR passages remain isolated from
  verified prose. Record remaining gaps, recommended follow-up reading, and any
  sources that require manual rescanning or replacement.
- **Test Scenarios:**
  - No `verified` claim points to a missing locator or quote.
  - All final deliverables use relative paths and consistent source IDs.
  - Remaining uncertainties are enumerated explicitly in the QA checklist.
- **Acceptance criteria:** The literature base is auditable, any unresolved
  issues are explicit, and the final outputs are ready for colleague use.

## Testing Strategy

- **Artifact completeness:** Verify that the inventory, conversions, ledger,
  matrix, summaries, synthesis, and matrix files all exist and reference one
  another consistently.
- **Path and schema checks:** Confirm relative-path usage, required frontmatter
  or schema fields, and stable source and claim IDs across artifacts.
- **Claim traceability:** Sample and then exhaustively check that each
  substantive sentence in summaries and synthesis maps to a verified claim with
  an exact quote and locator.
- **OCR uncertainty control:** Ensure any unresolved OCR or layout ambiguity is
  tagged in the converted Markdown and excluded from `verified` claims.
- **Normative compliance:** Confirm that framing, caveat placement, and
  comparison baseline follow the resolved decisions in
  `.cg-docs/research/normative-decisions/beyond-gdp-literature-review.md`.

### Research Integrity Checks

- **P0: Fabricated or unverifiable citation guard.** No substantive claim may
  appear in a summary or synthesis unless it resolves to a verified claim row
  with an exact quote and locator.
- **P0: Seed present in all random code.** Not expected for this writing task,
  but if any OCR, sampling, or analysis script introduces randomness, add an
  explicit seed and record it in the relevant artifact.
- **P0: Specification logged in manifest if estimation code appears.** Not part
  of the current writing task. If the workflow expands into analytical scripts,
  log estimation runs in `.cg-docs/research/results/manifest.json`.
- **P1: Identification diagnostic test if causal estimation appears.** Not part
  of the current writing task. If later summaries incorporate new causal
  estimators run in-repo, require the matching diagnostic before reporting the
  result.

## Normative Decisions

This plan commits to the following recorded study decisions in
`.cg-docs/research/normative-decisions/beyond-gdp-literature-review.md`:

- `ND-beyond-gdp-literature-review-001`: Use neutral descriptive language about
  classification changes and discuss distributional implications only where the
  source supports them.
- `ND-beyond-gdp-literature-review-002`: Foreground limitations and uncertainty
  alongside the claims they qualify, with cross-cutting limits summarized in
  the consolidated review where useful.
- `ND-beyond-gdp-literature-review-003`: Use the World Bank income groups as
  the primary comparison baseline.

The plan also adopts the resolved workflow choices already recorded in the same
register: the corpus is limited to the eight PDFs and one DOCX, excluded
artifacts are inventoried but not summarized, page-marked verbatim Markdown is
required, and sentence-level claim mapping with exact quotes is mandatory.

## Self-Review

- The task type is clear and drives a writing-centered evidence workflow.
- The plan includes the relevant P0 checks for evidence integrity and the
  conditional safeguards for any later code with randomness or estimation.
- No derivation references are required because this is not an Implementation
  task.
- Acceptance criteria are specific and testable at the artifact level.
- All consequential plan commitments are covered by the recorded study register.