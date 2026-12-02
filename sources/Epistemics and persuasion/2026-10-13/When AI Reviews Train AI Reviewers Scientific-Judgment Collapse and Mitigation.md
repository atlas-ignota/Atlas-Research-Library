---
type: "source"
kind: "paper"
title: "When AI Reviews Train AI Reviewers: Scientific-Judgment Collapse and Mitigation"
author: ["Ho, Sy-Tuyen", "Liu, Minghui", "Tran, Hieu", "Huang, Furong"]
issued: 2026-09-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.20942"
doi: "10.48550/arXiv.2609.20942"
arxiv: "2609.20942"
accessed: "2026-10-13"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["AI-assisted peer review and scientific judgment", "Algorithmic monoculture and collective diversity"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# When AI Reviews Train AI Reviewers: Scientific-Judgment Collapse and Mitigation

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read main text and appendices B–G; filtering details from A. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Developer preprint; authors supported by government, philanthropic and corporate funding. Controlled comparison supports a mechanism within this setup, not ecosystem-wide collapse forecasts.

## Facts

- Controlled study covers one recursive training step in one family/domain. "one recursive step" (AppendixG Limitations). As of 2026-09-17; original. [Source checked](https://arxiv.org/html/2609.20942v1). ^f1
- Same-paper semantic distance drops roughly .159 to .142, about 11%, with zero to full explicit synthetic exposure. "same-paper semantic diversity" (2.3.2 observation/metric). As of 2026-09-17; original. [Source checked](https://arxiv.org/html/2609.20942v1). ^f2

## Views

- Ho and colleagues call this scientific-judgment collapse and propose curated training plus activation steering. Moderate evidence for distributional narrowing; the stronger label risks conflating stylistic diversity with scientific judgment. ^v1

## Summary

The study examines a controlled step in which an AI reviewer generates reviews that help train successor reviewers. Starting from Llama 3.1 8B, the researchers train on earlier official conference reviews and vary how many reviews in the subsequent training stage are explicitly model-generated. Official reviews may already contain AI assistance, so the manipulated fraction does not measure all synthetic influence. Shared initialization and training settings help isolate the specified mixture within one model family and scientific domain.

Increasing synthetic exposure narrows rating distributions and reduces embedding-based diversity. Same-paper semantic distance falls from approximately 0.159 to 0.142 between zero and full synthetic exposure, an eleven-percent reduction. This captures representational similarity, not whether reviewers identify fewer valid scientific concerns. The mitigation system combines curated training and activation steering. Steering raises agreement with at least one official rating from 73.85% to 75.40%, while mean absolute distance barely changes and same-paper diversity slightly decreases.

Three generation runs do not establish training-seed robustness or effects across repeated generations. Invalid ratings are excluded after retries, and curated-system comparisons alter data and procedure together. Official ratings are institutional references rather than scientific ground truth. The controlled narrowing is a relevant feedback warning, but stronger claims about judgment collapse require human evaluation of factual critique, error detection, specificity, and editorial outcomes. More diverse reviews can still be wrong, and accurate reviews can converge.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Controlled study covers one recursive training step in one family/domain. (AppendixG Limitations; see Facts).
- Same-paper semantic distance drops roughly .159 to .142, about 11%, with zero to full explicit synthetic exposure. (2.3.2 observation/metric; see Facts).

## Methods and limits

Single family/domain, fixed training mixtures and three generation runs; no training-seed robustness. Single model family/domain; three generation runs do not establish training-seed robustness. Invalid ratings are excluded after up to ten retries. Steering slightly reduces same-paper diversity and does not improve mean absolute rating distance. Curated-system comparisons change training data and procedure together. No human audit establishes better error detection, factual critique or editorial outcomes.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2609.20942v1); checked passages are linked individually in Facts.
- The named bibliographic helper was attempted for 2609.20942 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.

## Source check qualifications

- Steering slightly lowers same-paper diversity and changes MAD 1.077 to 1.079; agreement is not critique correctness.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2609.20942) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2609.20942\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Ho, Sy-Tuyen","Liu, Minghui","Tran, Hieu","Huang, Furong"]. Previous issued: "2026-09-17". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
