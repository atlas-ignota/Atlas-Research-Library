---
type: source
kind: paper
title: "AutoResearchBench: Benchmarking AI Agents on Complex Scientific Literature Discovery"
author: ["Xiong, Lei","Luo, Kun","Xia, Ziyi","Zhang, Wenbo","Yao, Jin-Ge","Liu, Zheng","Shao, Jingying","Chen, Jianlyu","Qian, Hongjin","Yang, Xi","Yu, Qian","Li, Hao","Yue, Chen","Du, Xiaan","Wang, Yuyang","Liu, Yesheng","Xu, Haiyu","Dou, Zhicheng"]
issued: "2026-04-28"
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.25256"
arxiv: "2604.25256"
license: "CC BY-NC-SA 4.0"
accessed: 2026-10-14
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AutoResearchBench: Benchmarking AI Agents on Complex Scientific Literature Discovery

**Provenance.** Benchmark-developer preprint, exact arXiv v1 HTML. Reading scope: Read abstract/introduction, dataset statistics, main-results commentary, appendix verification and limitations; figures/code not inspected.

**Who is behind it.** AutoResearchBench Team; developers constructing and evaluating their benchmark, with RUC contacts. Author affiliation/funding details beyond team listing not verified.

## Facts

- The benchmark has 1,000 queries: "600 Deep, 400 Wide" (§2.3). (§2.3; as of 2026-04-28; original source). ^f1
- Deep task screening rejects an instance if a human verifier finds the answer within a "10-minute budget" (Appendix D.1, Stage 3). (Appendix D.1, Stage 3; as of 2026-04-28; original source). ^f2

## Views

- The team attributes failures to fine-grained scientific constraint checking, evidence use and stopping decisions. Their broad autonomous-research framing exceeds this fixed CS search setting. ^v1

## Summary

AutoResearchBench constructs demanding scientific literature-search tasks rather than sampling all research work. Its human-screening rule deliberately excludes easier discovery questions, making the task population unusually difficult. The reported suite therefore helps diagnose constraint checking and evidence retrieval in that setting. Failure rates should retain their task and system definitions, particularly where a small end-to-end evaluation uses a different denominator from the principal benchmark.

The team attributes failures to fine-grained scientific constraint checking, evidence use and stopping decisions. Their broad autonomous-research framing exceeds this fixed CS search setting.

Library assessment based on the imported draft and sampled checks: Hard-case selection removes easy searches. Appendix E's single search tool compresses snippets from the beginning of stored text; full-corpus availability is not unrestricted full-paper access by the agent.

Gold-set construction descriptions conflict: main text requires unanimous model agreement, Appendix D majority voting and sampled human audits. Sonnet Wide IoU also differs between Tables 2/9. Resolve these before relying on rankings.

Repeated-run oracle-best results are not deployable selection policies. Fixed CS corpus, ambiguous semantic boundaries and limited end-to-end samples constrain generalization. Library note: preserve constraint-level evidence and distinguish discovery coverage from verification quality.

Selected hard searches in a fixed CS corpus. Deep exact-paper accuracy; Wide set IoU. Appendix B acknowledges corpus/domain limits and uncertain exhaustive boundaries.

Read abstract/introduction, dataset statistics, main-results commentary, appendix verification and limitations; figures/code not inspected.

## Key numbers

- No quantitative effect estimate is established by the sampled passages; this source’s contribution here is conceptual or institutional.

## Methods and limits

Selected hard searches in a fixed CS corpus. Deep exact-paper accuracy; Wide set IoU. Appendix B acknowledges corpus/domain limits and uncertain exhaustive boundaries.

## Source check

Two quoted draft facts were checked against the primary text. Main text says unanimous three-model agreement; Appendix D.2 says majority vote and 50% sampled human audit. Preserve inconsistency. Headline under-10% is not all end-to-end systems: GPT Deep Research Table 2 is 11/50.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2604.25256v1)
