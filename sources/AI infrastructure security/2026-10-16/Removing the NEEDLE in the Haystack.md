---
type: "source"
kind: "paper"
title: "Removing the NEEDLE in the Haystack: Backdoor Removal in LLMs via Weight Orthogonalisation"
author: ["Kim, Minoo","Lampos, Vasileios","Drayson, George"]
issued: "2026-09-29"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.00348"
arxiv: "2610.00348"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Backdoor removal and behavioral recovery"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2610.00348v1"
---

# Removing the NEEDLE in the Haystack: Backdoor Removal in LLMs via Weight Orthogonalisation

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2610.00348v1). Scope: Byline/date/license, §3.1, §5.2, Table 1 HTML, Appendix B.3, Acknowledgments; results table checked against explicit prose and labeled HTML cells.

## Who is behind it

UCL/Locai Labs own-method preprint under review; Locai funded/supported MSc project; EPSRC/UKRI and AIRR compute support acknowledged.

## Facts

- Requires "white-box access", known trigger/insertion rule and calibration prompts, with no clean reference model (§3.1). Original author threat model as of 2026-09-29. ^f1
- Across six conditions/model and 200 triggered prompts/condition, mean "ASR" falls 99.50%→1.67% for Gemma and 99.08%→5.00% for Qwen (§5.2; Table 1; B.3). Scoring is keyword/string matching; original experiments as of 2026-09-29. ^f2

## Views

- Kim et al. favor targeted editing when the trigger is already known; their preprint does not certify cleanliness. ^v1

## Reading limits

No adaptive-evasion or post-edit retraining validation in this check; known trigger assumed.
