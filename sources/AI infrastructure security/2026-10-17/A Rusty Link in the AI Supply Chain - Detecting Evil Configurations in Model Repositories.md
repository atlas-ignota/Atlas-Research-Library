---
type: "source"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "A Rusty Link in the AI Supply Chain: Detecting Evil Configurations in Model Repositories"
author: ["Ding, Ziqi","Fu, Qian","Ding, Junchen","Deng, Gelei","Liu, Yi","Li, Yuekang"]
issued: "2025-05-02"
publisher: "arXiv"
arxiv: "2505.01067"
link: "http://arxiv.org/abs/2505.01067"
version: "v1"
license: "arXiv.org perpetual non-exclusive license"
imported-from: "dot escher 2026-10-17/A Rusty Link in the AI Supply Chain - Detecting Evil Configurations in Model Repositories.md"
---

# A Rusty Link in the AI Supply Chain: Detecting Evil Configurations in Model Repositories

## Provenance
Escher draft checked against original v1 methods/results HTML and PDF Table 1, visually inspected. Bibliography verified with bib; no artifacts executed. HTML §§IV–V correspond to decimal PDF §§4–5.

## Who is behind it
Authors are affiliated with UNSW Sydney, CSIRO Data61, Nanyang Technological University and Quantstamp. They build ConfigScan and manually check its judgments; this is investigator evaluation, not independent deployment validation. No study funding declaration was identified in the reviewed material.

## Facts
- ConfigScan is a "hybrid tool that combines rule-based and LLM-based approaches" (§IV), using configuration, README and runtime context. Original May 2025 tool description. ^f1
- The collection covers 150,000 Hugging Face repository names: "we limited our collection to repository names" (§V-A). Content is retrieved on demand; this is not a download of every complete repository. Original May 2025 study. ^f2
- Rule-based suspicious-repository counts are 13,091 file-risk, 1,324 website-risk and 35,761 repository-risk (Table I, PDF p.4). The table's file-risk configuration count is also "13,091", whereas the prose says "13,901" (§V-A). Original May 2025 counts, visually checked; flags are not confirmed malware. ^f3
- API/time constraints limit follow-on analysis to 1,000 flagged repositories; two findings involve "references to unknown repositories" (§V-B). Authors manually check the remaining negatives. Original May 2025 selected sample, not measured recall in unflagged repositories. ^f4

## Views
- Ding and colleagues advocate context-aware screening and describe high accuracy/low false positives. The introduction calls two configurations malicious, while results establish potential risks from unknown references; the narrower results wording is retained (§V-B/Conclusion). No quantitative uncertainty is supplied. ^v1

## Summary
The paper treats model configuration as a supply-chain surface: file paths, URLs and repository references can direct runtime libraries toward untrusted dependencies. Rules first flag suspicious elements; an LLM then examines context to reduce broad rule-based warnings. The initial collection identifies repository names, with contents fetched when needed.

The empirical conclusion is narrower than the introductory language. The second-stage sample contains only preflagged repositories, and the final two cases are unknown-reference risks. The experiment neither establishes that those references executed malware nor measures the detector's recall among initially unflagged repositories. An internal file-count discrepancy further limits literal use of its totals. The work contributes a screening mechanism and cases to inspect, rather than a guarantee of safe ingestion or a population prevalence estimate.

## Key numbers
150,000 repository names (§V-A); 1,000 preflagged repositories and two unknown-reference findings (§V-B). Table I file-risk count 13,091 conflicts with prose 13,901.

## Methods and limits
Selected sample and same-author manual checks; table alignment checked in PDF p.4. No execution test, independent ground truth, authenticity check or unflagged-population evaluation.
