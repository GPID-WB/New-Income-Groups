---
date: 2026-08-02
title: "Literature review provenance audit"
scope: ".cg-docs/research/**; .cg-docs/plans/2026-08-02-evidence-first-literature-review-plan.md; .gitignore"
findings:
  P0.1: fixed
  P0.2: fixed
  P1.1: fixed
  P1.2: fixed
  P1.3: fixed
  P2.1: fixed
  P2.2: fixed
  P2.3: fixed
  P3.1: fixed
---

# Review Findings

Task type resolved from plan: `Writing`

Review depth: `standard`

Scope note: the working-tree diff was clean at review time, so scope was anchored from the active literature-review handoff artifacts under `.cg-docs/research/` plus the linked plan and supporting repository metadata.

Dispatch notes:
- `@cr-mathematical-verification` skipped — no derivation files found.
- `@cr-identification-audit` skipped — no identification signals detected.
- `@cr-specification-analysis`, `@cr-econometric-reasoning`, `@cr-ml-methodology`, `@cr-replication-package` not dispatched because the resolved task type is `Writing`.
- `@cr-measurement-integrity` skipped — no measurement artifacts in scope.

## P0 — Blocking (must fix before any output is shared)

**[P0.1]** `.cg-docs/research/evidence/claim-evidence-matrix.yaml:6`, `.cg-docs/research/evidence/claim-evidence-matrix.yaml:9`, `.cg-docs/research/evidence/verification-log.md:8`, `.cg-docs/research/evidence/verification-log.md:15`, `.cg-docs/plans/2026-08-02-evidence-first-literature-review-plan.md:134` — PDF-backed claims are marked `verified`, but their locators resolve only to line numbers in derived Markdown while the underlying PDF sources remain `partial` and still require manual page mapping. That breaks the plan’s requirement for exact quotes with resolvable locators in authoritative originals and makes the current `verified` status stronger than the evidence chain supports.
Also detected by `@cr-provenance-audit`, `@cg-testing`, `@cg-data-quality`, and `@cg-architecture`.

**[P0.2]** `.cg-docs/research/manuscript/beyond-gdp-literature-review.md:23`, `.cg-docs/research/manuscript/beyond-gdp-literature-review.md:30`, `.cg-docs/research/manuscript/beyond-gdp-literature-review.md:46`, `.cg-docs/research/manuscript/beyond-gdp-literature-review.md:51`, `.cg-docs/plans/2026-08-02-evidence-first-literature-review-plan.md:175` — The manuscript makes substantive synthesis claims such as “reform-not-replacement strategy,” “direct design mandate,” and “heterogeneity ... is structural, not noise” without separate claim rows or an explicit label that these sentences are analyst interpretation. The plan requires every substantive synthesis sentence to resolve to verified claims, so the current manuscript overstates its auditability.
Also detected by `@cr-provenance-audit`, `@cr-academic-writing`, and `@cg-testing`.

## P1 — Critical (must fix before results are finalized)

**[P1.1]** `.cg-docs/research/evidence/conversion-toolchain.md:10` — The conversion workflow is not reproducible from versioned artifacts because the toolchain is documented only as `markitdown` invoked through the host-specific path `/usr/local/bin/python3 -m markitdown`. No environment specification or lock artifact accompanies that instruction, so another machine cannot recreate the conversion environment deterministically from the repository.
Also detected by `@cg-reproducibility`.

**[P1.2]** `.cg-docs/research/evidence/verification-log.md:59`, `.cg-docs/research/evidence/verification-log.md:63`, `.cg-docs/research/evidence/resource-inventory.json:203`, `.cg-docs/research/evidence/resource-inventory.json:210` — `S009` is labeled `exact-with-markup`, but the only preserved uncertainty note is `markitdown conversion error: 1`. The artifact set does not record what failed, what fallback path produced the final Markdown, or what manual reconciliation justified promoting the source to exact status.
Also detected by `@cg-reproducibility`, `@cg-testing`, and `@cg-documentation`.

**[P1.3]** `.cg-docs/research/normative-decisions/beyond-gdp-literature-review.md:68`, `.cg-docs/research/normative-decisions/beyond-gdp-literature-review.md:73`, `.cg-docs/research/scoping/beyond-gdp-literature-review.md:79`, `.cg-docs/plans/2026-08-02-evidence-first-literature-review-plan.md:249` — Corpus-boundary and unreadable-page handling rules are still listed under “Workflow decisions requiring confirmation,” but downstream artifacts already treat those rules as settled. That leaves a governance gap around what counts as admissible evidence and when uncertain recovered text can enter verified claims.
Also detected by `@cr-research-integrity`.

## P2 — Important (fix before submission)

**[P2.1]** `.cg-docs/research/evidence/resource-comparison-matrix.md:8`, `.cg-docs/research/evidence/resource-comparison-matrix.md:10`, `.cg-docs/plans/2026-08-02-evidence-first-literature-review-plan.md:172` — The comparison matrix does not implement the structure promised in the plan. The plan calls for separate coverage of concepts, indicators, thresholds, methods, and design criteria, but the current matrix collapses concepts into “core contribution” and merges indicator and threshold relevance into one column.
Also detected by `@cg-data-quality`.

**[P2.2]** `.gitignore:39`, `.cg-docs/research/evidence/resource-inventory.json:216`, `.cg-docs/plans/2026-08-02-evidence-first-literature-review-plan.md:60` — The declared corpus is not fully reproducible from a fresh clone because `resources/income groups.eml` is counted in the inventory and review scope as an excluded artifact, but the same file is ignored by Git. A collaborator cloning the repository will not receive the full declared corpus boundary.
Also detected by `@cg-version-control`.

**[P2.3]** `.cg-docs/research/evidence/resource-inventory.json:27`, `.cg-docs/research/evidence/resource-inventory.json:142`, `.cg-docs/research/evidence/resource-inventory.json:210` — The `verification_similarity` field is exposed as if it were a meaningful quality metric, but no reviewed document defines what it measures, how it is computed, or how it should relate to `verification_status`. In its current form it is easy to misread as a validated score.
Also detected by `@cg-code-quality`, `@cg-reproducibility`, and `@cg-documentation`.

## P3 — Advisory

**[P3.1]** `.cg-docs/research/normative-decisions/beyond-gdp-literature-review.md:3`, `.cg-docs/research/normative-decisions/beyond-gdp-literature-review.md:13` — The normative register is structurally confusing for readers because the file status is `resolved` while the main section header is still “Pending decisions.” The entries themselves are resolved, but the presentation makes the register look unfinished.
Also detected by `@cr-academic-writing` and `@cg-documentation`.

## Assumptions

- This review treated `.cg-docs/research/` as the primary review surface because the active-state handoff points to `/cr-review` and the working-tree diff did not provide a narrower changed-file scope.
- Converted source transcriptions were reviewed as evidence artifacts, not as polished prose deliverables.

## Monte Carlo Verification

Monte Carlo verification not applicable: the resolved task type is `Writing`, not `Theory/Modeling` or `Implementation`.