---
type: "source"
kind: "paper"
title: "Read the Paper, Write the Code: Agentic Reproduction of Social-Science Results"
author: ["Kohler, Benjamin", "Zollikofer, David", "Einsiedler, Johanna", "Hoyle, Alexander", "Ash, Elliott"]
issued: 2026-04-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.21965"
arxiv: "2604.21965"
accessed: "2026-10-13"
tier: 2
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Read the Paper, Write the Code: Agentic Reproduction of Social-Science Results

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read main PDF and audit appendix B; arXiv metadata identifies September revision. Screenshots unavailable; figures interpreted only where prose supplies values. Two source Facts were checked against author-upload text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Developer evaluation, selected reproducible studies; extended version of forthcoming conference paper. Strong task design, limited generalization.

## Facts

- The benchmark contains 48 social-science papers classified fully reproducible by I4Replication. "48 papers" (Section 4.1, p.7). As of 2026-09-29; original. [Source checked](https://elliottash.com/papers/Kohler-Zollikofer-Einsiedler-Hoyle-Ash-Read-Paper-Write-Code-Agentic-Reproduction-Social-Science-Results.pdf). ^f1
- The best OpenCode GPT-5.4 configuration matches signs in 91% of generated coefficients, excluding missing outputs. "91%" (Section 5.1, p.9). As of 2026-09-29; original. [Source checked](https://elliottash.com/papers/Kohler-Zollikofer-Einsiedler-Hoyle-Ash-Read-Paper-Write-Code-Agentic-Reproduction-Social-Science-Results.pdf). ^f2

## Views

- Kohler and colleagues identify underspecified methods as a major barrier. Weight cautiously: LLM-based error attribution is not expert adjudication. Greater effort accompanies better results; no matched-compute experiment identifies its causal contribution. ^v1

## Summary

Kohler and colleagues evaluate agents reimplementing empirical social-science analyses from extracted methods and original data while withholding the original code and numerical results. Their dataset contains 48 papers classified fully reproducible by I4Replication. The pipeline extracts tables and methods, runs agent-generated analyses and compares outputs at the cell level. Its best configuration, GPT-5.4 with OpenCode, recovers coefficient signs in approximately 91% of generated cases. Missing coefficients are excluded from that headline, so it is neither a whole-paper success rate nor an unconditional measure of all requested estimates.

Selected reproducible studies make the task tractable but constrain generalization to less documented or unavailable-data research. Failed table extraction and missing outputs further narrow denominators. Coarse performance grades can also conceal instability: about half of estimated coefficients differ substantially across repeated runs when scaled by the original standard errors. Error attribution identifies underspecified methods as a major barrier, but model-based classification is not independent expert adjudication. Greater token use accompanies better performance without a matched-compute experiment establishing its causal contribution.

Estimates falling inside original confidence intervals do not establish exact reproduction or statistical equivalence, and reproduced code cannot validate causal identification. Small pre- versus post-training-cutoff comparisons cannot exclude contamination, while audit flags and reruns cannot prove impermeable isolation. The September 29 date identifies the repository revision; the linked author PDF itself has an undated header.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- The benchmark contains 48 social-science papers classified fully reproducible by I4Replication. (Section 4.1, p.7; see Facts).
- The best OpenCode GPT-5.4 configuration matches signs in 91% of generated coefficients, excluding missing outputs. (Section 5.1, p.9; see Facts).

## Methods and limits

Selected reproducible papers and extraction-dependent completed coefficients constrain the headline denominator. Missing outputs and failed table extraction narrow headline denominators. Five pre-cutoff versus five post-cutoff papers cannot exclude contamination, including post-training. Audit flags and reruns do not prove impermeable isolation. An estimate inside the original confidence interval is neither exact reproduction nor a equivalence test. Reproducing code cannot validate causal identification.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2604.21965); checked passages are linked individually in Facts.
- The named bibliographic helper was attempted for 2604.21965 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.

## Source check qualifications

- The author PDF header is undated; September 29 is the arXiv revision date, independently verified.
