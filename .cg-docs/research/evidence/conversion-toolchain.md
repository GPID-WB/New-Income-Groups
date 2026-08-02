---
created: 2026-08-02
study: beyond-gdp-literature-review
converter: "markitdown@markitdown 0.1.7"
status: active
---

# Conversion Toolchain

- Repository environment spec: `.cg-docs/research/evidence/markitdown-requirements.txt`.
- Canonical setup:
	1. Create an isolated environment with `python -m venv .venv-markitdown`.
	2. Activate the environment for the current shell.
	3. Install the pinned toolchain with `python -m pip install -r .cg-docs/research/evidence/markitdown-requirements.txt`.
	4. Invoke the converter as `python -m markitdown <input> > <output>`.
- Historical local execution note: initial local runs used `/usr/local/bin/python3`; the repository-canonical invocation is the environment-activated `python -m markitdown` command above.
- Version: `markitdown 0.1.7`.
- Source policy: original files in `resources/` are authoritative.
- Converted Markdown policy: treated as indexing/transcription artifacts only.
- OCR policy: use OCR only when extractor output is incomplete; manually verify before marking exact.
- Page markers: convert form-feed boundaries to explicit `<!-- page: N -->` markers when present.
- If page boundaries are unavailable from converter output, annotate with `page-markers: unavailable-from-converter` and keep verification pending or partial.
- DOCX recovery policy: if an initial run emits a non-zero exit before dependencies are fully provisioned, retain only the final accepted Markdown and record the manual reconciliation basis before marking `exact-with-markup`.
- Excluded artifacts: `.webloc` and `.eml` are inventoried but not summarized.
