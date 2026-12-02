---
type: "source"
kind: "paper"
title: "Cross-Session Threats in AI Agents: Benchmark, Evaluation, and Algorithms"
author:
  - "Azarafrooz, Ari"
issued: "2026-04-22"
publisher: "arXiv"
arxiv: "2604.21131"
link: "http://arxiv.org/abs/2604.21131"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Agent monitor attack construction and detection timing"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2604.21131v1"
written-by: "gpt-6"
---

# Cross-Session Threats in AI Agents: Benchmark, Evaluation, and Algorithms

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2604.21131v1. Source artifacts and independent replication were not audited.

## Who is behind it
Ari Azarafrooz/Intrinsec AI evaluates an author-built benchmark and reference reader; the corpus is synthetic and the artifacts were not independently reproduced.

## Facts
- Table 15 gives full-log attack recall of 0.885 before rewriting and 0.500 after rewriting over 26 attack scenarios, corresponding to 23/26 and 13/26; false positives remain zero of 14 pristine and seven of 14 hard-benign scenarios. Exact excerpt: "Full-Log Correlator" (§6.2, Table15 DOM headers/rows). As of 2026-11-05. Original source findings/account. ^f1
- The benchmark is explicitly synthetic, and rewriting uses model feedback rather than observing real production attacks. Exact excerpt: "Synthetic data, by construction." (§7.3, Hard limitations acknowledged up front; §6.2). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Azarafrooz, Ari: Ari Azarafrooz cautions that the small scenario counts make reported differences directional and that confidence intervals can be wider than observed effects. (§7.3, Statistical power). ^v1

## Summary
This benchmark studies how attack evidence is diluted or rewritten across many agent sessions. It compares a session judge, a full-log correlator and a bounded memory reader on synthetic attack and benign scenarios. In Table 15, the full-log correlator’s attack recall falls from 23 of 26 under dilution to 13 of 26 after cross-session rewriting; hard-benign false positives remain 7 of 14 because benign scenarios are unchanged. The author explicitly labels the data synthetic and cautions about low statistical power. The rewrite procedure uses feedback from another model, but the endpoint is a transcript judgment rather than executed harmful tools. The memory comparison also changes the reader’s system prompt. A session-judge prose count conflicts with Table 15 and should remain excluded rather than reconciled by assumption.

## Key numbers
- Table 15 gives full-log attack recall of 0.885 before rewriting and 0.500 after rewriting over 26 attack scenarios, corresponding to 23/26 and 13/26; false positives remain zero of 14 pristine and seven of 14 hard-benign scenarios.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition established in the inspected edition. ArXiv non-exclusive licensing alone is not a prohibition under the user instructions; wanted is appropriate for deferred fulltext.

## 2026-11-06 — codex-1 — gpt-6

Archived Cross-Session Agent Threats - Audit Dilution and Synthetic Limits - Full text from https://arxiv.org/html/2604.21131v1. Preserved the source note's exact arXiv read edition, all supplied sections, references and appendices. Figures are represented by their original captions; graphics are omitted. The full text's Converter notes document reproduction basis, conversion and limits. Existing Summary, Key numbers and Methods and limits are retained. This completes the earlier wanted/deferred reproduction status. ^ft-c1-20261106
