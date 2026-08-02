---
date: 2026-08-02
title: "Milestone 1 Consultation Deck and Discussion Materials"
status: completed
completed-date: 2026-08-02
completed-phases: [1, 2, 3, 4]
current-phase: 4
scope: "Standard"
task-type: "Research Scoping"
brainstorm: ".cg-docs/brainstorms/2026-08-02-milestone-1-framing.md"
language: "R"
estimated-effort: "medium"
phases: 4
tags: [research, scoping, presentation, milestone-1]
---

# Milestone 1 Consultation Deck and Discussion Materials

## Research Context

- **Task type:** Research Scoping. The plan is for a colleague-facing decision
  deck that frames the problem, compares pathways and methods, and structures
  the next research conversation.
- **Approved framing:** Use a pathway-first, discussion-oriented consultation
  deck that leaves room for parallel pursuit of both pathways rather than
  forcing a binary choice.
- **Codebase patterns:** The repository is documentation-first. Existing
  artifacts use kebab-case names, YAML frontmatter, relative paths, and
  Markdown-first workflows under `.cg-docs/`.
- **Presentation surface:** No slide source exists yet. The recommended
  implementation surface is a Quarto reveal.js deck with a small SCSS theme so
  the presentation remains plain-text, version-controlled, and easy to revise.
  The first implementation gate is to confirm that Quarto can render a minimal
  HTML deck. PDF export and extensive custom styling remain deferred until the
  HTML content is stable and a PDF is confirmed as necessary for the meeting.
- **Evidence base available now:** The deck can draw from
  `.cg-docs/research/manuscript/beyond-gdp-literature-review.md`,
  `.cg-docs/research/evidence/resource-comparison-matrix.md`, and the
  per-source summaries in `.cg-docs/research/evidence/summaries/`.
- **Specification history:** No files exist yet in
  `.cg-docs/research/specifications/`. Presentation-structure and evidence-use
  decisions will be recorded in the existing normative-decision register and in
  the new canonical decision log at
  `presentations/notes/milestone-1-decision-log.md`; no separate estimation
  specification is needed for this milestone.
- **Seed conventions:** No project-specific seed conventions were found. This
  deck should avoid pseudo-quantitative random graphics; if any randomized
  visual or sampling step is later introduced, it must set and record a seed.

## Phase 1: Deck Architecture and Message Control

### Step 1. Confirm the render path and scaffold the deck source

- **Files:**
  - `presentations/milestone-1-consultation.qmd`
  - `presentations/styles.scss`
  - `presentations/_quarto.yml`
  - `presentations/notes/milestone-1-toolchain-check.md`
- **Details:** First check whether `quarto` is available and record the version
  or the blocking setup issue in the toolchain note. If it is available, create
  a minimal reveal.js deck with `theme: [default, styles.scss]`, slide numbers,
  widescreen layout, and speaker-note support, then render it to HTML. Keep the
  YAML lean and store styling choices in `styles.scss`. Treat the HTML deck as
  the default milestone output; do not make PDF export a prerequisite.
- **Test Scenarios:**
  - The Quarto version check succeeds or records a concrete setup blocker.
  - If Quarto is available, the deck renders with placeholder slides to HTML.
  - Theme wiring works and custom SCSS is applied without blocking content work.
  - Slide navigation, slide numbers, and speaker notes behave as expected.
- **Acceptance criteria:** The render path is verified and recorded. If Quarto
  is available, a minimal HTML deck provides a stable source file for the rest
  of the work. If it is unavailable, the blocker and a content-first fallback
  are explicit before drafting continues.

### Step 2. Convert the brainstorm into a plain-language slide skeleton

- **Files:**
  - `presentations/milestone-1-consultation.qmd`
  - `presentations/notes/milestone-1-speaking-notes.md`
- **Details:** Translate the approved brainstorm into a slide skeleton with one
  core message per slide. Use short, reader-friendly titles that state the
  takeaway rather than technical topic labels. Move caveats, technical nuance,
  and source reminders into speaking notes rather than overloading the slides.
- **Test Scenarios:**
  - Every planned slide has a clear purpose and a single main message.
  - No slide depends on dense paragraph text to make its point.
  - Speaking notes capture nuance that was intentionally removed from the main
    slide body.
- **Acceptance criteria:** The full slide sequence exists in draft form and is
  understandable to a colleague who has not read the repo documentation.

## Phase 2: Evidence-Grounded Content Drafting

### Step 3. Map slide claims to project evidence and framing sources

- **Files:**
  - `presentations/notes/milestone-1-evidence-map.md`
  - `presentations/milestone-1-consultation.qmd`
- **Details:** Build a claim-level evidence map rather than a file-level source
  list. Give each substantive presentation claim a stable presentation claim
  ID and record its claim type, source or framing artifact, verification status,
  source locator, and intended treatment: `on-slide`, `speaker-notes`,
  `appendix`, or `blocked`. For literature synthesis claims, record the
  upstream claim IDs from `claim-evidence-matrix.yaml`; for project-framing
  statements, link to the relevant normative-decision ID or charter section.
  Distinguish clearly between evidence-backed statements and project
  interpretation. Where literature claims remain partial because page-mapped
  PDF verification is incomplete, keep them notes-only, appendix-only, or
  blocked rather than presenting them as settled slide claims.
- **Test Scenarios:**
  - Every substantive slide claim has a stable ID and a recorded treatment.
  - Synthesis claims list their upstream claim IDs and verification status.
  - Provisional claims are restricted to notes or appendix unless verified.
  - No on-slide claim lacks a traceable source, decision, or explicit label as
    project interpretation.
- **Acceptance criteria:** The deck has a claim-level evidence map that supports
  internal review, preserves the repo's provenance model, and prevents
  unsupported presentation language.

### Step 4. Draft the pathway and method comparison slides

- **Files:**
  - `presentations/milestone-1-consultation.qmd`
  - `presentations/assets/pathway-comparison-table.md`
  - `presentations/assets/method-cards.md`
- **Details:** Build the core comparison slides using repeated templates so
  colleagues can compare like with like. For each pathway and method family,
  include: what it is, why it could help, what it risks missing, and what kind
  of evidence would be needed next. Use plain language in the slide body and
  keep methodological precision in speaker notes and appendix material.
- **Test Scenarios:**
  - The two pathway overview slides use parallel structure.
  - The method slides define unfamiliar terms before using them.
  - Readers can compare approaches without needing oral explanation for basic
    orientation.
- **Acceptance criteria:** The deck contains a rigorous but non-technical
  comparison of the main pathways and method families.

## Phase 3: Reader-Friendly Design and Discussion Facilitation

### Step 5. Build a reader-friendly visual system

- **Files:**
  - `presentations/styles.scss`
  - `presentations/milestone-1-consultation.qmd`
  - `presentations/assets/`.
- **Details:** Create a restrained visual system with clear hierarchy,
  generous spacing, high contrast, and repeated slide patterns. Favor card
  layouts, two-column comparisons, and short tables over dense bullets. Keep
  the main deck free of equations and heavy jargon. If technical terms are
  necessary, pair them immediately with a plain-language gloss.
- **Test Scenarios:**
  - Slide titles are readable at presentation distance.
  - No content slide exceeds the agreed density rules.
  - Visual hierarchy makes the key comparison obvious within a few seconds.
- **Acceptance criteria:** The deck is visually consistent, easy to follow,
  and suitable for a mixed technical audience.

### Step 6. Add guided discussion and decision-capture slides

- **Files:**
  - `presentations/milestone-1-consultation.qmd`
  - `presentations/notes/facilitator-prompts.md`
  - `presentations/assets/discussion-grid.md`
  - `presentations/notes/milestone-1-decision-log.md`
- **Details:** End the deck with structured prompts that invite discussion on
  both pathways, method priorities within each pathway, and the possibility of
  parallel or hybrid work. Include a simple discussion grid or summary slide
  that can be filled in during or after the meeting to record pathway views,
  promising methods, evidence gaps, and the proposed direction: Pathway 1,
  Pathway 2, both in parallel, or a hybrid architecture such as an income
  backbone with non-income diagnostics. Use the decision log as the canonical
  record of the discussion outcome and unresolved questions.
- **Test Scenarios:**
  - The prompts are open enough to permit parallel-pathway feedback.
  - The prompts explicitly permit a hybrid architecture outcome.
  - The prompts are specific enough to produce a usable next-step record.
  - No slide language implies that a forced binary decision is required.
- **Acceptance criteria:** The deck can function as a real facilitation tool,
  not only as a static briefing document, and the discussion outcome has a
  canonical, reproducible record.

## Phase 4: Quality Assurance and Handoff

### Step 7. Run reader-friendliness, provenance, and consistency QA

- **Files:**
  - `presentations/milestone-1-consultation.qmd`
  - `presentations/notes/milestone-1-evidence-map.md`
  - `presentations/notes/milestone-1-decision-log.md`
  - `presentations/notes/milestone-1-qa.md`
- **Details:** Review the deck for three failure modes: unnecessary jargon,
  unsupported claims, and drift from the approved milestone framing. Confirm
  that the deck keeps the high-income-threshold concern co-equal with the other
  two problems, uses current World Bank income groups as the baseline, presents
  coverage/update/comparability as considerations rather than the lead framing
  device, and keeps data availability and data-quality handling visible in the
  criteria comparison. Check every on-slide claim against the claim-level
  evidence map and verify that the decision log records any hybrid or parallel
  recommendation without collapsing it into a forced pathway choice.
- **Test Scenarios:**
  - Every slide title states a takeaway or a question.
  - Every substantive claim appears in the evidence map with a treatment and
    verification status.
  - The deck remains consistent with the study's normative decisions.
- **Acceptance criteria:** QA findings are resolved or explicitly logged before
  the deck is shared.

### Step 8. Render, review, and package the meeting version

- **Files:**
  - `presentations/milestone-1-consultation.qmd`
  - `presentations/output/milestone-1-consultation.html`
  - `presentations/notes/post-meeting-template.md`
- **Details:** Render the deck, review pacing and readability in present mode,
  and package the HTML meeting version. Prepare a short post-meeting template
  to capture pathway reactions, preferred methods, unresolved questions, and
  any recommendation to pursue one pathway, both pathways in parallel, or a
  hybrid architecture. Export PDF only after the HTML version is stable and a
  concrete meeting need for PDF has been confirmed.
- **Test Scenarios:**
  - The deck renders without layout breaks.
  - Comparison tables remain readable in presentation view.
  - Links, appendix navigation, and the HTML output resolve correctly.
- **Acceptance criteria:** A shareable HTML meeting deck and a lightweight
  meeting record template are ready for use. PDF export is optional and is not
  a blocker unless the meeting requires it.

## Slide-by-Slide Outline

### Slide 1. Title and purpose

- **Purpose:** Set the consultation objective and meeting tone.
- **Key content:** Project title, one-sentence purpose, and a subtitle that
  says the session is about comparing pathways and methods rather than making a
  premature final choice.
- **Design note:** Clean title slide with one strong sentence, minimal text,
  and no technical jargon.

### Slide 2. Why revisit income groups now?

- **Purpose:** Establish practical relevance quickly.
- **Key content:** A short explanation that the current system remains useful,
  but the project is revisiting whether it is conceptually strong enough as a
  development classification.
- **Design note:** Use a short narrative block or two-column setup, not a dense
  agenda slide.

### Slide 3. Three problems with the current framework

- **Purpose:** Present the motivating diagnosis.
- **Key content:** Three co-equal cards: weak conceptual justification for
  thresholds, limits of income-only classification, and the possibility that
  the high-income threshold is too low.
- **Design note:** Three-card layout with one line of explanation under each
  card.

### Slide 4. What a better classification should try to achieve

- **Purpose:** Introduce the comparison criteria in plain language.
- **Key content:** Interpretability, conceptual clarity, usefulness for global
  country comparison, update feasibility, temporal comparability, robustness,
  data availability, and data-quality handling.
- **Design note:** Present these as design considerations, not as an abstract
  filter list.

### Slide 5. Pathway 1 overview: a conceptually grounded income-group system

- **Purpose:** Explain the first pathway clearly.
- **Key content:** Keep income groups, but improve the rationale for where the
  boundaries sit by using a small set of development anchors.
- **Design note:** Show a simple flow from development anchors to income
  thresholds to final groups.

### Slide 6. Method options inside Pathway 1

- **Purpose:** Show that the pathway contains real choices.
- **Key content:** Threshold calibration with a small indicator set; latent
  score or index mapped back to income thresholds.
- **Design note:** Two method cards using the same structure: what it is, what
  it buys us, what could go wrong.

### Slide 7. Pathway 2 overview: a multidimensional development classification

- **Purpose:** Explain the second pathway clearly.
- **Key content:** Use income and non-income indicators jointly to form a
  classification that does not reduce everything back to one income cutoff.
- **Design note:** Use a parallel structure to Slide 5 so the comparison is
  intuitive.

### Slide 8. Method options inside Pathway 2

- **Purpose:** Show the main multidimensional method families.
- **Key content:** Cluster-based typology, composite index with classification
  bands, and bottleneck or minimum-standard rules.
- **Design note:** Three method cards with plain-language labels and a short
  caution line for each.

### Slide 9. Cross-pathway comparison

- **Purpose:** Bring the two pathways into the same frame.
- **Key content:** A compact comparison across interpretability, conceptual
  reach, feasibility, comparability over time, and transparency of choices.
- **Design note:** Use a short table or matrix, not bullets.

### Slide 10. What the literature is already telling us

- **Purpose:** Show that the discussion is evidence-informed.
- **Key content:** A small set of grounded takeaways from the current review,
  including support for a WBG-compatible reform path and for a meaningful
  multidimensional alternative.
- **Design note:** Keep wording cautious where evidence remains provisional.

### Slide 11. Questions for discussion

- **Purpose:** Turn the deck into a facilitation tool.
- **Key content:** Which pathway seems most promising now? Is there a case for
  parallel pursuit? Is a hybrid architecture, such as an income backbone plus
  non-income diagnostics, more useful than either pathway alone? Which methods
  within each pathway deserve priority? What evidence would help narrow the
  field?
- **Design note:** Large questions, sparse text, and room for discussion.

### Slide 12. Appendix and technical notes

- **Purpose:** Preserve rigor without burdening the main storyline.
- **Key content:** Definitions, method detail, source references, and caveats
  that are too technical for the main deck.
- **Design note:** Use appendix slides and speaker notes rather than crowding
  the main presentation.

## Slide Design Principles

- Use one main idea per slide.
- Write slide titles as takeaways or questions, not topic labels.
- Keep visible slide text short enough to read in under 20 seconds.
- Define technical terms in plain language the first time they appear.
- Use repeated visual templates for comparisons so readers do not have to
  relearn the layout.
- Put nuance, caveats, and source detail into speaker notes or appendix slides.
- Avoid decorative charts when no real empirical result exists yet.
- Prefer conceptual diagrams, pathway cards, and comparison tables over dense
  bullet lists.

## Testing Strategy

- **Narrative testing:** Check that a reader can understand the deck's logic
  slide by slide without oral rescue from the presenter.
- **Density testing:** Confirm that no slide is overcrowded and that the main
  claim is visible within a few seconds.
- **Evidence testing:** Verify that all substantive statements resolve to the
  claim-level evidence map or to explicit project-framing decisions, with
  synthesis claims linked to their upstream claim IDs.
- **Render testing:** Confirm the Quarto HTML render path and inspect the HTML
  deck for layout failures, unreadable tables, and broken links. Test PDF only
  if that output is later required.

### Research integrity checks

- **P0: Seed present in all random code.** Not expected for the main deck. If a
  random visual or illustrative sampling step is later introduced, add an
  explicit seed and record it.
- **P0: Derivation cross-reference.** Not applicable for this Research Scoping
  task.
- **P0: Specification logged in manifest.** Not expected unless the deck grows
  into estimation-backed analysis; if that occurs, log the run in
  `.cg-docs/research/results/manifest.json`.
- **P1: Identification diagnostic test.** Not expected unless new causal
  estimation is introduced into presentation claims.

## Normative Decisions

This plan commits to the following recorded study decisions in
`.cg-docs/research/normative-decisions/project-framing-and-colleague-consultation.md`:

- `ND-project-framing-and-colleague-consultation-001`: Use current World Bank
  income groups as the primary comparison baseline.
- `ND-project-framing-and-colleague-consultation-002`: Use the presentation to
  facilitate a guided discussion on the pathways and their methods while
  leaving room for parallel pursuit.
- `ND-project-framing-and-colleague-consultation-003`: Present global
  coverage, annual updating, and temporal comparability as important design
  considerations rather than as the dominant framing device.
- `ND-project-framing-and-colleague-consultation-004`: Present the
  high-income-threshold concern as one of three co-equal problems.

No additional consequential value-laden choice is introduced here without an
existing recorded human decision.

## Self-Review

- The task type is explicit and drives the plan structure.
- The plan includes the relevant P0 and P1 research-integrity checks for a
  presentation-scoping task.
- No derivation reference is required because this is not an Implementation
  task.
- Acceptance criteria are specific and testable at the artifact level.
- Measurement/classification concerns appear in the deck content and evidence
  mapping steps, while weighting sensitivity and cluster validity remain future
  empirical-work items rather than false milestone-1 deliverables.