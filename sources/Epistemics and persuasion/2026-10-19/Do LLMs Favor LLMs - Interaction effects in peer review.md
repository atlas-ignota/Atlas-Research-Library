---
type: "source"
kind: "paper"
title: "Do LLMs Favor LLMs? Quantifying Interaction Effects in Peer Review"
author: ["Sharma, Vibhhu","Joachims, Thorsten","Dean, Sarah"]
issued: "2026-06-25"
publisher: "Proceedings of the 2026 ACM Conference on Fairness, Accountability, and Transparency"
link: "https://doi.org/10.1145/3805689.3806505"
doi: "10.1145/3805689.3806505"
arxiv: "2601.20920"
tier: 1
bib: "verified"
license: "CC BY 4.0"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI peer-review policies, detected use and submission outcomes"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Do LLMs Favor LLMs? Quantifying Interaction Effects in Peer Review

**Provenance.** Published FAccT edition, author-hosted at https://www.cs.cornell.edu/people/tj/publications/sharma_etal_26a.pdf. Appendix A.11 adds ICLR 2026 analysis absent from arXiv v1. Helper DOI/title matched; PDF licence and rendered tables checked. Do LLMs Favor LLMs - Interaction effects in peer review - Full text

**Who is behind it.** Cornell researchers studying scientific evaluation; the appendix applies a commercial detector rather than establishing true authorship.

## Facts

- A.11 combines moderate/heavy editing and full generation into AI-assisted, placing lightly edited and fully human reviews in the comparator: "the last 2 tags" (PDF p. 35). Paper-content bins 0–30% are the human comparator; higher bins are AI-assisted (same section). Original ICLR 2026 replication, published 2026-06-25. ^f1
- The overall interaction is +0.164 score points, 95% CI [0.093, 0.234]; within-paper differential is 0.1356, p=.0002, described as "Effect size: small" (Tables 46–47, PDF p. 35). Original observational estimates; row/column alignment visually verified. ^f2
- Restricted-subset interaction is +0.066, CI [−0.130, 0.262], p=.509 (Table 48, PDF p. 36). Caption says "accepted papers only", but prose defines mean rating >5.39; this inconsistency is unresolved. Original estimate. ^f3

## Views

- Authors describe a small positive interaction in the full sample, with attenuation under quality restrictions. ^v1

## Summary

The later appendix tests the interaction between detector-assessed AI use in papers and reviews, rather than fully generated reviews alone. Same-paper comparisons help address composition but do not identify causation.

## Key numbers

- See Facts; zero-compatible restricted estimate must accompany the overall result.

## Methods and limits

- Detector errors and observational selection remain; scores do not measure factual-error rates or scientific truth.
