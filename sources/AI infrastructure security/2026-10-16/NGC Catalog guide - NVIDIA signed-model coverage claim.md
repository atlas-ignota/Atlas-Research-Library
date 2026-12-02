---
type: "source"
kind: "webpage"
title: "NGC Catalog User Guide — NVIDIA Signed Models in the NGC Catalog"
author: ["NVIDIA"]
publisher: "NVIDIA NGC documentation"
link: "https://docs.nvidia.com/ngc/latest/ngc-catalog-user-guide.html#nvidia-signed-models-in-the-ngc-catalog"
bib: "page"
tier: 3
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NGC Catalog User Guide — NVIDIA Signed Models in the NGC Catalog

## Provenance
Official NGC guide, §2.17.6 read in the downloaded page, found through signing-adoption searches. This is distinct from the existing [[NVIDIA NIM - Model signature verification]] document. No publication date for this living section was established.

## Who is behind it
NVIDIA operates NGC and supplies the signing and verification instructions. Coverage is a vendor assertion, not an independently enumerated model sample.

## Facts
- NVIDIA says it integrated the “OpenSSF model signing framework” and “Beginning in April 2025, all NVIDIA models published on the NGC Catalog are signed” (§2.17.6). Original provider claim, accessed October 16, 2026. Scope is NVIDIA publications; no raw model/version count, historical backfill list or all-publisher NGC denominator is given. ^f1
- The guide exposes a “Has Signed Version” field in the model-list CLI, plus signed indicators and signature downloads (§2.17.6.1–3). Original operational interface description, accessed 2026-10-16. A model with some signed version does not establish that every version is signed or every downloader verifies. ^f2

## Views
- NVIDIA describes signatures as checking origin and unchanged files (§2.17.6). The section does not claim they establish safe model behavior or quantify verifier adoption. ^v1
