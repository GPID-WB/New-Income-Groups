---
date: 2026-08-02
title: "Milestone 1 Consultation Deck Review"
scope: ".cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md; .cg-docs/brainstorms/2026-08-02-milestone-1-framing.md; .cg-docs/research/scoping/project-framing-and-colleague-consultation.md; .cg-docs/research/normative-decisions/project-framing-and-colleague-consultation.md; .cg-docs/work-reports/2026-08-02-cr-work-milestone-1-consultation-deck.md; presentations/milestone-1-consultation.qmd; presentations/_quarto.yml; presentations/styles.scss; presentations/notes/*.md; presentations/assets/*.md"
findings:
  P0.1: open
  P0.2: open
  P1.1: open
  P1.2: open
  P1.3: open
  P2.1: open
  P2.2: open
  P2.3: open
  P2.4: open
  P2.5: open
  P3.1: open
---

# Review Findings

Generated HTML output, Quarto cache folders, and workflow-state pointers were
excluded from substantive methodology review, except where they exposed
provenance, reproducibility, or generated-artifact policy risks.

Skipped agents and guards:
- `@cr-mathematical-verification` skipped — no derivation files found.
- `@cr-identification-audit` skipped — no identification patterns found in scope.
- `@cr-measurement-integrity` skipped — no measurement artifacts in scope.
- `@cr-replication-package` skipped — task type is not Reproducibility.

No relevant brain entries were found because `.cg-docs/BRAIN.md` is absent.

## P0 — Blocking (must fix before any output is shared)

**[P0.1]** [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L118) presents literature-synthesis claims as main-slide takeaways even though the evidence map marks the matching claims `PC006`–`PC008` as `speaker-notes` only in [presentations/notes/milestone-1-evidence-map.md](presentations/notes/milestone-1-evidence-map.md#L16) and the plan requires provisional synthesis to stay in notes, appendix, or blocked status in [.cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md](.cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md#L108). The slide’s caveat does not neutralize the overstatement because the section still leads with “evidence supports” bullets. Also detected by `@cg-code-quality`, `@cg-testing`, `@cg-documentation`, `@cr-research-integrity`, `@cr-provenance-audit`, and `@cr-academic-writing`.

**[P0.2]** [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L86) through [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L115) contain substantive pathway, method, and comparison judgments that are not mapped in the claim-level evidence map, despite the rule in [presentations/notes/milestone-1-evidence-map.md](presentations/notes/milestone-1-evidence-map.md#L26) that unmapped future claims are blocked. This includes the cross-pathway ratings and method-comparison statements that currently drive the decision discussion but have no claim IDs, treatment status, or provenance classification. Also detected by `@cg-testing`, `@cg-data-quality`, `@cr-provenance-audit`, `@cr-research-integrity`, and `@cr-specification-analysis`.

## P1 — Critical (must fix before results are finalized)

**[P1.1]** The generated-artifact contract is inconsistent and currently broken. The plan and work report point to [presentations/output/milestone-1-consultation.html](presentations/output/milestone-1-consultation.html), but the actual render landed under [presentations/presentations/output/milestone-1-consultation.html](presentations/presentations/output/milestone-1-consultation.html), and [presentations/_quarto.yml](presentations/_quarto.yml#L1) does not pin a canonical output directory. In the same area, `.gitignore` does not clearly protect Quarto build output and cache state from accidental staging. Also detected by `@cg-reproducibility`, `@cg-version-control`, `@cg-documentation`, and `@cg-performance`.

**[P1.2]** [presentations/styles.scss](presentations/styles.scss#L3) depends on remote Google Fonts, making the supposedly shareable HTML deck network-dependent and potentially non-deterministic across offline or restricted environments. That external dependency is not fully documented in [presentations/notes/milestone-1-toolchain-check.md](presentations/notes/milestone-1-toolchain-check.md#L1). Also detected by `@cg-reproducibility`, `@cg-performance`, and `@cr-publication-output`.

**[P1.3]** The cross-pathway comparison layer embeds hidden selection logic. Ratings such as “Very strong,” “Usually easier,” and “High” in [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L110) and [presentations/assets/pathway-comparison-table.md](presentations/assets/pathway-comparison-table.md#L10) materially steer pathway choice without exposing the criteria, weighting rule, or whether these are evidence-backed findings versus presenter heuristics. That conflicts with the scoping-stage goal of avoiding false precision. Also detected by `@cg-data-quality`, `@cr-specification-analysis`, `@cr-academic-writing`, `@cr-research-integrity`, and `@cr-publication-output`.

## P2 — Important (fix before submission)

**[P2.1]** Reveal.js configuration is duplicated across [presentations/_quarto.yml](presentations/_quarto.yml#L5) and [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L6), creating a two-place configuration model that will drift as soon as deck settings change. Also detected by `@cg-code-quality`, `@cg-performance`, and `@cg-architecture`.

**[P2.2]** The deck content is duplicated between [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L84) and the source-draft assets [presentations/assets/method-cards.md](presentations/assets/method-cards.md#L7) and [presentations/assets/pathway-comparison-table.md](presentations/assets/pathway-comparison-table.md#L7), leaving parallel sources of truth for the same slide content. Also detected by `@cg-code-quality`, `@cg-performance`, and `@cg-architecture`.

**[P2.3]** The decision-capture package is incomplete for real meeting outcomes. The canonical artifacts in [presentations/notes/milestone-1-decision-log.md](presentations/notes/milestone-1-decision-log.md#L17), [presentations/assets/discussion-grid.md](presentations/assets/discussion-grid.md#L9), and [presentations/notes/post-meeting-template.md](presentations/notes/post-meeting-template.md#L18) do not clearly capture a timeboxed parallel-work recommendation, narrowing triggers, or unresolved unit-of-analysis issues already acknowledged in [.cg-docs/research/scoping/project-framing-and-colleague-consultation.md](.cg-docs/research/scoping/project-framing-and-colleague-consultation.md#L31). Also detected by `@cg-testing`, `@cg-documentation`, and `@cr-publication-output`.

**[P2.4]** The toolchain and QA records overstate completion. [presentations/notes/milestone-1-toolchain-check.md](presentations/notes/milestone-1-toolchain-check.md#L1) records only a version check rather than the full render command and output contract, while [presentations/notes/milestone-1-qa.md](presentations/notes/milestone-1-qa.md#L1) is marked completed even though the render path and PDF requirement remain unresolved in practice. Also detected by `@cg-testing`, `@cg-reproducibility`, and `@cr-publication-output`.

**[P2.5]** The reader-friendly presentation standard is only partially met. Several slide titles remain topic labels instead of takeaways or questions, jargon-first method labels are not immediately glossed, the main deck exposes an internal provenance caveat on-slide, and the deck ends on an appendix placeholder rather than a stronger synthesis or next-step close. See [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L84), [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L101), [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L125), and [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L139). Also detected by `@cr-academic-writing` and `@cr-publication-output`.

## P3 — Advisory

**[P3.1]** Frontmatter field naming is inconsistent across workflow artifacts: the plan uses `task-type` in [.cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md](.cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md#L7), while the brainstorm and scoping memo use `task_type` in [.cg-docs/brainstorms/2026-08-02-milestone-1-framing.md](.cg-docs/brainstorms/2026-08-02-milestone-1-framing.md#L5) and [.cg-docs/research/scoping/project-framing-and-colleague-consultation.md](.cg-docs/research/scoping/project-framing-and-colleague-consultation.md#L3). This makes future machine parsing more brittle.

Monte Carlo verification deferred until P0 findings are resolved.