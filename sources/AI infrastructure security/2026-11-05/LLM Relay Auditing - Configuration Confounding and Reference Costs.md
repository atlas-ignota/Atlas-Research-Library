---
type: "source"
kind: "paper"
title: "Is Your LLM Relay Serving What It Claims? A low-cost and high-power test for LLM Relay Auditing"
author:
  - "Miao, Fangran"
  - "Niu, Shengjie"
  - "Huang, Jian"
  - "Li, Ting"
issued: "2026-10-27"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.37086"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
arxiv: "2610.37086"
original: "https://arxiv.org/html/2610.37086v1"
written-by: "gpt-6"
---

# Is Your LLM Relay Serving What It Claims? A low-cost and high-power test for LLM Relay Auditing

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2610.37086v1. Source artifacts and independent replication were not audited.

## Who is behind it
An academic author team tests its own distributional audit method; controlled substitution experiments are not confirmed incidents involving dishonest providers.

## Facts
- The controlled relay experiment covers 240 ordered substitution pairs among 16 models, with 250 fresh requests per audit and 1,000 audits per claimed–serving pair. Exact excerpt: "240 ordered substitution pairs" (§5.2 RQ1). As of 2026-11-05. Original source findings/account. ^f1
- Each reusable reference fingerprint requires 5,000 requests in total, separate from the requests used by an individual audit. Exact excerpt: "5,000 requests in total" (§5.3 RQ2). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Fangran Miao; Shengjie Niu; Jian Huang; Ting Li: Miao and colleagues conclude that even nominally minor configuration overrides can depart detectably from the reference fingerprint, so model identity alone does not explain all rejections. (§5.4). ^v1

## Summary
The authors test whether a suspect relay endpoint’s output distribution matches a trusted reference model. A controlled set of sixteen models gives 240 ordered substitution pairs; each audit collects 250 fresh responses across five probes, and experiments repeat audits per pair. The reference itself costs 5,000 requests per model and is reused, so low ongoing audit cost excludes setup. Configuration changes with unchanged model identity can cause rejection, demonstrating that distribution discrepancy does not by itself identify substituted weights. The cost-analysis accuracy averages one honest and fifteen substitute cases equally rather than using field prevalence. Trusted references, representative sampling and probe secrecy are material assumptions; a provider could route recognizable probes to the genuine model. Attribution and mixture results use fingerprint simulations and should not be presented as live mixed-routing validation.

## Key numbers
- The controlled relay experiment covers 240 ordered substitution pairs among 16 models, with 250 fresh requests per audit and 1,000 audits per claimed–serving pair.
- Each reusable reference fingerprint requires 5,000 requests in total, separate from the requests used by an individual audit.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
A full-text conversion is now available; the inspected edition and reproduction basis are recorded in its Converter notes.

## Full-text conversion — 2026-11-06 — codex-1 — gpt-6

LLM Relay Auditing - Full text reproduces the [inspected edition](https://arxiv.org/html/2610.37086v1). The substantive publisher HTML article is included with section headings. Table 1 was restored from visually checked PDF pp. 9–10. Appendices A and B are referenced but absent from both inspected editions. Conversion limitations and reproduction basis are recorded in Converter notes; this is a full-text handling pass, not an independent replication or a fresh review of all existing factual blocks. ^ft-c1-20261106-relay
