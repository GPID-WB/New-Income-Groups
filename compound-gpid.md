---
project-name: "New-Income-Groups"
team: "DECDG / GPID -- World Bank"
created: "2026-08-02"
last-reviewed: "2026-08-02"
---

# New-Income-Groups

## Objective

The project aims to develop a new approach to classify countries by development status beyond the current World Bank income groups methodology. It addresses three identified flaws: thresholds for income group separation lack transparent conceptual justification; income/GDP alone is insufficient to capture development heterogeneity, motivating the "Beyond GDP" initiative; and the high-income country threshold is too low. It investigates grounding threshold decisions in multidimensional indicators while mapping results back to GNI/GDP per capita for operational simplicity, alongside a direct multidimensional classification using clustering, indexing, or indicator minimums.

## Key Deliverables

- Presentation of the problem and scope of approaches
- Detailed methodology for selected approaches
- R code for analytical work
- Classification thresholds
- Analytical report
- Journal publication

## Constraints

- `.gitignore` separates Compound GPID managed files from project code and configuration.
- `resources/` contains academic PDFs, policy documents, and conceptual resources; no `data/` directory for processed datasets is present.

## Current Focus

The first milestone is to prepare a presentation for colleague consultation that defines the problem, compares two pathways -- a conceptually grounded alternative to income groups and a fully multidimensional development classification -- and lays out candidate methods and design criteria. In parallel, we will build a provenance-preserving, machine-readable literature base by inventorying resources, retaining originals, converting them to Markdown with Microsoft's `markitdown` package, recording mappings and conversion metadata in JSON, and producing brief literature summaries. The Compound GPID CR research workflow, evidence-provenance practices, and research-integrity checks will guide this work. Colleague feedback and the literature review will then determine pathway priorities, the indicator shortlist, and the empirical research design, with global country coverage, annual updating, and temporal comparability treated as core criteria.
