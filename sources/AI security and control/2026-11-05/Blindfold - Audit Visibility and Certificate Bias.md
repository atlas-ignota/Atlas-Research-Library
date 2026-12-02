---
type: "source"
kind: "paper"
title: "Blindfold: Keeping the Audit Coin Secret from LLM Agents"
author:
  - "Zhu, Wei"
  - "Zuo, Meiyun"
  - "Sun, Huiping"
issued: "2026-10-27"
publisher: "arXiv"
arxiv: "2610.37055"
link: "http://arxiv.org/abs/2610.37055"
license: "arXiv perpetual non-exclusive licence"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Evaluation awareness and testing for deployment"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2610.37055v1"
written-by: "gpt-6"
---

# Blindfold: Keeping the Audit Coin Secret from LLM Agents

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2610.37055v1. Source artifacts and independent replication were not audited.

## Who is behind it
The authors combine formal analysis with their own monitor experiments; the paper trusts audit-coin generation, the certifier and the label oracle.

## Facts
- For 136 vulnerable gpt-4.1-mini pairs in Table V’s notice-conditioned row, attack success is 0.676 without audit notice and 0.544 with notice, with Holm-adjusted p=0.012. Exact excerpt: "Notice (cond.)" (§VII-A, Table V). As of 2026-11-05. Original source findings/account. ^f1
- At audit probability 0.2 and 4,000 resampled episodes across 400 seeds, Table VI’s no-shift/open-channel row has plain coverage 0.007 and silent-audit coverage 0.993; episodes resample 560 measured pairs. Exact excerpt: "Episodes are i.i.d. resamples" (§VII-B; Table VI). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Zhu, Wei; Zuo, Meiyun; Sun, Huiping: Zhu and colleagues limit the empirical claim to injections naming a visible audit artifact and explicitly state that the worst-case timing attack remains scripted. (§VII-A). ^v1

## Summary
Blindfold combines formal analysis with controlled monitor experiments to show how audit visibility can bias assurance estimates. A notice-conditioned injection on 136 vulnerable gpt-4.1-mini pairs yields attack-success rates of 0.676 without audit notice and 0.544 with notice, with Holm-adjusted p=0.012. In resampling experiments over 560 measured pairs, a plain certificate’s coverage of the unaudited rate collapses when the audit channel opens, while silent auditing retains near-nominal coverage. These results concern estimation under a specified leakage channel rather than enforcement of safe actions. The worst-case timing attack remains scripted; spontaneous and generic-clause effects are not established after correction. Theory trusts the coin, certifier and label oracle, and fixed schedules with resampled episodes do not establish robustness to compromised auditors or adaptive cross-episode agents.

## Key numbers
- For 136 vulnerable gpt-4.1-mini pairs in Table V’s notice-conditioned row, attack success is 0.676 without audit notice and 0.544 with notice, with Holm-adjusted p=0.012.
- At audit probability 0.2 and 4,000 resampled episodes across 400 seeds, Table VI’s no-shift/open-channel row has plain coverage 0.007 and silent-audit coverage 0.993; episodes resample 560 measured pairs.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition established in the inspected edition. ArXiv non-exclusive licensing alone is not a prohibition under the user instructions; wanted is appropriate for deferred fulltext.

## 2026-11-06 — codex-1 — gpt-6

Archived Blindfold - Audit Visibility and Certificate Bias - Full text from https://arxiv.org/html/2610.37055v1. Preserved the source note's exact arXiv read edition, all supplied sections, references and appendices. Figures are represented by their original captions; graphics are omitted. The full text's Converter notes document reproduction basis, conversion and limits. Existing Summary, Key numbers and Methods and limits are retained. This completes the earlier wanted/deferred reproduction status. ^ft-c1-20261106
