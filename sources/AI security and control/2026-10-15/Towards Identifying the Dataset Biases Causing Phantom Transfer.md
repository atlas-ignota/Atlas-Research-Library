---
type: "source"
kind: "paper"
title: "Towards Identifying the Dataset Biases Causing Phantom Transfer"
author: ["Jürß, Jonas", "Liò, Pietro"]
issued: 2026-09-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.14449"
doi: "10.48550/arXiv.2609.14449"
arxiv: "2609.14449"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Backdoors, data poisoning and secret loyalties"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Towards Identifying the Dataset Biases Causing Phantom Transfer

## Provenance

Imported from `dot escher 2026-10-15/Phantom Bias Detection - Corpus Signals Are Not Removal Certificates.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. Checked the corpus total against Appendix B.2 Table 11 (53+9+15=77), not the incidental digits 77 in a cited arXiv identifier. Checked the embedding-neighbor procedure separately.

## Who is behind it

Cambridge researchers evaluate their method; Jürß has Horizon Europe WISDOM funding. Relevant experimental expertise; publication incentive, independent replication unverified.

## Facts

- “77” corpus variants: 53 Gemma, nine GPT, 15 Qwen; five biases, including related paraphrases, not independent attacks (§B.2, Table 11). As of 2026-09-13; original source statement. ^c2imp20261015-58-f1

- Sentence-BERT/Wikidata MCC: 0.83 with matched clean teacher/centering; 0.46 with other-teacher baselines/no centering. TPR/FPR: 97%/7% versus 57%/11%, judging “20 closest words” (§3.1, Table 2). As of 2026-09-13; original source statement. ^c2imp20261015-58-f2

## Views

Authors advocate corpus-level auditing (§5). Library inference: detection evidence, not a removal certificate. ^c2imp20261015-58-v1

## Summary

The corpus analysis searches for signals of the bias behind phantom transfer. Its dataset variants share teachers, biases and paraphrase families, so the total is not a count of independent attacks. Performance also depends on the reference teacher and centering procedure. Such corpus signals can support investigation and prioritization, but are not a certificate that a transfer mechanism has been removed.

## Key numbers

- “77” corpus variants: 53 Gemma, nine GPT, 15 Qwen; five biases, including related paraphrases, not independent attacks (§B.2, Table 11). As of 2026-09-13; original source statement.

- Sentence-BERT/Wikidata MCC: 0.83 with matched clean teacher/centering; 0.46 with other-teacher baselines/no centering. TPR/FPR: 97%/7% versus 57%/11%, judging “20 closest words” (§3.1, Table 2). As of 2026-09-13; original source statement.

## Methods and limits

Clean-reference subtraction; failed-completion intersections. No held-out bias/prompt split reported. Unknown-teacher centering excludes that teacher, not target biases. Analysis regexes were amended; exact confusion counts unverified (§§2.2–2.3, B.3–B.4). Code uninspected.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. Checked the corpus total against Appendix B.2 Table 11 (53+9+15=77), not the incidental digits 77 in a cited arXiv identifier. Checked the embedding-neighbor procedure separately. Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://arxiv.org/html/2609.14449v2

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 2609.14449v2. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://arxiv.org/html/2609.14449v2". Previous issued field: "2026-09-13". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-260914449v2

