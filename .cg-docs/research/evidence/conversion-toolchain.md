---
created: 2026-08-02
study: beyond-gdp-literature-review
converter: "markitdown@markitdown 0.1.7"
status: active
---

# Conversion Toolchain

- Converter: markitdown via `/usr/local/bin/python3 -m markitdown`.
- Version: `markitdown 0.1.7`.
- Source policy: original files in `resources/` are authoritative.
- Converted Markdown policy: treated as indexing/transcription artifacts only.
- OCR policy: use OCR only when extractor output is incomplete; manually verify before marking exact.
- Page markers: convert form-feed boundaries to explicit `<!-- page: N -->` markers when present.
- If page boundaries are unavailable from converter output, annotate with `page-markers: unavailable-from-converter` and keep verification pending or partial.
- Excluded artifacts: `.webloc` and `.eml` are inventoried but not summarized.
