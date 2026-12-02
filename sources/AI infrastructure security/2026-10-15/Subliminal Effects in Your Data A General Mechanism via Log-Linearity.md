---
type: "source"
kind: "paper"
title: "Subliminal Effects in Your Data: A General Mechanism via Log-Linearity"
author: ["Aden-Ali, Ishaq", "Golowich, Noah", "Liu, Allen", "Shetty, Abhishek", "Moitra, Ankur", "Haghtalab, Nika"]
issued: 2026-02-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.04863"
doi: "10.48550/arXiv.2602.04863"
arxiv: "2602.04863"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Subliminal learning and inherited hidden behavior"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Subliminal Effects in Your Data: A General Mechanism via Log-Linearity

## Provenance

Imported from `dot escher 2026-10-15/Subliminal Effects in Your Data - Log-Linearity and Transfer Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Berkeley/Microsoft Research/NYU/MIT researchers; NSF/ONR/philanthropic support. Method developers assessing their theory; preprint.

## Facts

- Theorem C.1 assumes models are "approximately linearly represented": shared fixed embeddings, unrestricted representability, well-behaved data and sufficiently accurate optimization; conclusion concerns log-odds correlation, not universal behavioral transfer. As of 2026-02-04; original source statement. ^c2imp20261015-69-f1

- Experiments use "preference data" (Appendix A): selected tulu2.5 subsets with direct preference optimization, not generated-number supervised fine-tuning. As of 2026-02-04; original source statement. ^c2imp20261015-69-f2

## Views

Aden-Ali and colleagues propose shared representations explain cross-model transfer (§4). Plausible mechanism, limited generality: selected pairs and imperfect shared-subspace evidence. ^c2imp20261015-69-v1

## Summary

Animal scoring: 10 prompts × 100 generations (§3.1). Cross-family translation can degenerate (§3.2). Appendix C.1 explicitly does not establish the theorem’s entrywise approximation bound. Persona effects depend on evaluation prompt (B.3.2); no deployment-risk rate follows.

## Key numbers

- Theorem C.1 assumes models are "approximately linearly represented": shared fixed embeddings, unrestricted representability, well-behaved data and sufficiently accurate optimization; conclusion concerns log-odds correlation, not universal behavioral transfer. As of 2026-02-04; original source statement.

- Experiments use "preference data" (Appendix A): selected tulu2.5 subsets with direct preference optimization, not generated-number supervised fine-tuning. As of 2026-02-04; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://arxiv.org/abs/2602.04863v1
- https://arxiv.org/html/2602.04863v1

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 2602.04863v1. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://arxiv.org/abs/2602.04863v1". Previous issued field: "2026-02-04". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-260204863v1

