---
date: 2026-08-02
title: "Milestone 1 Consultation Deck Review (Post-Fix)"
scope: ".cg-docs/brainstorms/2026-08-02-milestone-1-framing.md; .cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md; .cg-docs/research/scoping/project-framing-and-colleague-consultation.md; .cg-docs/research/normative-decisions/project-framing-and-colleague-consultation.md; .cg-docs/work-reports/2026-08-02-cr-work-milestone-1-consultation-deck.md; .cg-docs/active-state/current.json; .gitignore; presentations/milestone-1-consultation.qmd; presentations/_quarto.yml; presentations/styles.scss; presentations/assets/*.md; presentations/notes/*.md"
findings:
  P0.1: fixed
  P0.2: fixed
  P1.1: fixed
  P1.2: fixed
  P1.3: fixed
  P2.1: open
  P2.2: open
  P2.3: open
  P2.4: open
  P3.1: open
  P3.2: open
---

# Review Findings

Status update: `P0.1`, `P0.2`, `P1.1`, `P1.2`, and `P1.3` were fixed in the
workspace on 2026-08-02 after this review snapshot was written. The findings
below are preserved as the original review record.

Generated HTML output under `presentations/output/` and the previous review report
were excluded from substantive content review, except where they exposed
artifact-contract or provenance risks.

Skipped agents and guards:
- `@cr-mathematical-verification` skipped — no derivation files found.
- `@cr-identification-audit` skipped — no authored identification patterns found in scope; generated `highlight.js` false positives were excluded.
- `@cr-measurement-integrity` skipped — no measurement artifacts in scope.
- `@cr-replication-package` skipped — task type is not Reproducibility.

No relevant brain entries were found because `.cg-docs/BRAIN.md` is absent.

## P0 — Blocking (must fix before any output is shared)

**[P0.1]** [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L26) says the three concerns “keep showing up in our evidence,” but the mapped records for those points in [presentations/notes/milestone-1-evidence-map.md](presentations/notes/milestone-1-evidence-map.md#L14) through [presentations/notes/milestone-1-evidence-map.md](presentations/notes/milestone-1-evidence-map.md#L17) classify them as project-framing claims from charter artifacts rather than verified literature findings. That overstates the empirical status of the motivating diagnosis on the main slide. Also detected by `@cr-academic-writing`.

**[P0.2]** [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L145) through [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L149) say the provisional synthesis in speaker notes corresponds to `PC006-PC008`, but the actual speaker-notes-only synthesis rows are [presentations/notes/milestone-1-evidence-map.md](presentations/notes/milestone-1-evidence-map.md#L31) through [presentations/notes/milestone-1-evidence-map.md](presentations/notes/milestone-1-evidence-map.md#L33). The cited `PC006-PC008` rows are unrelated project-framing claims. This breaks claim-to-evidence traceability for the provisional literature synthesis. Also detected by `@cr-provenance-audit` and `@cg-data-quality`.

## P1 — Critical (must fix before results are finalized)

**[P1.1]** The durable artifact contract is still inconsistent. Tracked workflow-state files mark [presentations/output/milestone-1-consultation.html](presentations/output/milestone-1-consultation.html) as the canonical ready artifact in [.cg-docs/active-state/current.json](.cg-docs/active-state/current.json#L19), [.cg-docs/active-state/current.json](.cg-docs/active-state/current.json#L56), [presentations/notes/milestone-1-toolchain-check.md](presentations/notes/milestone-1-toolchain-check.md#L12), and [.cg-docs/work-reports/2026-08-02-cr-work-milestone-1-consultation-deck.md](.cg-docs/work-reports/2026-08-02-cr-work-milestone-1-consultation-deck.md#L62), but [.gitignore](.gitignore#L44) excludes that output tree, and the toolchain note still describes the sidecar build assets imprecisely in [presentations/notes/milestone-1-toolchain-check.md](presentations/notes/milestone-1-toolchain-check.md#L20). A clean clone can therefore retain the “ready” metadata while losing the artifact it claims to verify. Also detected by `@cg-reproducibility`, `@cg-version-control`, and `@cr-publication-output`.

**[P1.2]** [.cg-docs/active-state/current.json](.cg-docs/active-state/current.json#L27) says there are no unresolved decisions and [`.cg-docs/active-state/current.json`](.cg-docs/active-state/current.json#L10) through [`.cg-docs/active-state/current.json`](.cg-docs/active-state/current.json#L23) mark all evidence checks as passed, but the scoping memo still says the treatment of territories, small states, and fragile-data contexts remains unresolved in [.cg-docs/research/scoping/project-framing-and-colleague-consultation.md](.cg-docs/research/scoping/project-framing-and-colleague-consultation.md#L23), the decision log still shows core meeting outcomes as pending in [presentations/notes/milestone-1-decision-log.md](presentations/notes/milestone-1-decision-log.md#L19) through [presentations/notes/milestone-1-decision-log.md](presentations/notes/milestone-1-decision-log.md#L26), and the evidence map remains explicitly draft in [presentations/notes/milestone-1-evidence-map.md](presentations/notes/milestone-1-evidence-map.md#L4). The machine-readable state overstates closure. Also detected by `@cg-testing` and `@cg-architecture`.

**[P1.3]** [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L79) promises “Three ways to test Pathway 1 first,” but the slide only presents two methods in [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L81) and [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L85). This is a visible credibility defect in the core comparison section. Also detected by `@cr-specification-analysis`, `@cr-academic-writing`, and `@cr-publication-output`.

## P2 — Important (fix before submission)

**[P2.1]** The scoping package no longer preserves “gather more evidence before narrowing” as an explicit valid consultation outcome, even though the brainstorm allows it in [.cg-docs/brainstorms/2026-08-02-milestone-1-framing.md](.cg-docs/brainstorms/2026-08-02-milestone-1-framing.md#L39). The closing deck material in [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L152), the facilitator prompts in [presentations/notes/facilitator-prompts.md](presentations/notes/facilitator-prompts.md#L19), and the post-meeting template in [presentations/notes/post-meeting-template.md](presentations/notes/post-meeting-template.md#L18) steer the meeting toward lead-path, parallel, or hybrid decisions only. That reintroduces premature narrowing into a consultation meant to preserve optionality. Also detected by `@cr-academic-writing`.

**[P2.2]** The method comparison structure has drifted away from the plan’s like-for-like template. The plan requires each method family to cover what it is, why it could help, what it risks missing, and what evidence is needed next in [.cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md](.cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md#L128). The deck methods in [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L81) through [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L111) now mostly carry a plain-language test plus evidence-needed-next, and missing-data governance is only explicit for some methods in [presentations/assets/method-cards.md](presentations/assets/method-cards.md#L35) through [presentations/assets/method-cards.md](presentations/assets/method-cards.md#L45). This weakens comparability across methods and leaves data-quality burdens unevenly surfaced. Also detected by `@cg-code-quality`, `@cg-data-quality`, and `@cr-academic-writing`.

**[P2.3]** The repository still maintains duplicate, unwired source layers for the core comparison content. The live deck authors method and rubric content directly in [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L79) and [presentations/milestone-1-consultation.qmd](presentations/milestone-1-consultation.qmd#L113), while parallel versions live in [presentations/assets/method-cards.md](presentations/assets/method-cards.md#L9), [presentations/assets/pathway-comparison-table.md](presentations/assets/pathway-comparison-table.md#L9), and [presentations/assets/discussion-grid.md](presentations/assets/discussion-grid.md#L7). The plan still treats those assets as implementation inputs in [.cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md](.cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md#L124). This leaves two competing sources of truth for the same scoping content. Also detected by `@cg-performance` and `@cg-architecture`.

**[P2.4]** The meeting-capture artifacts still diverge on what the canonical record should contain. The decision log is declared canonical in [presentations/notes/milestone-1-decision-log.md](presentations/notes/milestone-1-decision-log.md#L30), but the post-meeting template duplicates pathway, parallel, hybrid, method-priority, and evidence-gap fields in [presentations/notes/post-meeting-template.md](presentations/notes/post-meeting-template.md#L18) through [presentations/notes/post-meeting-template.md](presentations/notes/post-meeting-template.md#L23) without mirroring the decision-log schema or capturing the hybrid’s operational meaning requested in [presentations/assets/discussion-grid.md](presentations/assets/discussion-grid.md#L21). If the meeting lands on parallel or hybrid work, the first write-up can flatten pathway-specific priorities or lose the exact meaning of the hybrid. Also detected by `@cg-testing` and `@cr-provenance-audit`.

## P3 — Advisory

**[P3.1]** Supporting notes use inconsistent slide-numbering conventions. The evidence map counts the evidence and outcome material as Slides 11-13 in [presentations/notes/milestone-1-evidence-map.md](presentations/notes/milestone-1-evidence-map.md#L31) through [presentations/notes/milestone-1-evidence-map.md](presentations/notes/milestone-1-evidence-map.md#L37), while the speaking notes describe the same sections as Slides 10-11 in [presentations/notes/milestone-1-speaking-notes.md](presentations/notes/milestone-1-speaking-notes.md#L13) and [presentations/notes/milestone-1-speaking-notes.md](presentations/notes/milestone-1-speaking-notes.md#L14). Pick one convention and state whether the title slide counts.

**[P3.2]** Several support artifacts still carry stale or underdefined audit metadata. The evidence map has no legend for `Type` and `Verification Status` values even though it uses labels like `accepted`, `framing-approved`, and `synthesis-traceable` in [presentations/notes/milestone-1-evidence-map.md](presentations/notes/milestone-1-evidence-map.md#L9), the plan still contains historical precondition language such as “No slide source exists yet” in [.cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md](.cg-docs/plans/2026-08-02-milestone-1-consultation-deck-plan.md#L30), and the toolchain/ignore docs still preserve stale path hints like `presentations/presentations/` in [.gitignore](.gitignore#L45). These do not block the deck, but they make future review and maintenance harder than necessary.

Monte Carlo verification deferred until P0 findings are resolved.