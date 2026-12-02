---
type: "source"
kind: "paper"
title: "RLDISCOVER: LLM-driven co-evolution of reinforcement learning algorithms"
author: ["Li, Haoran", "Ge, Zengle", "Yuan, Xiaomin", "Lo, Yui", "Zhou, Songlin", "Ying, Jiahua", "Li, Haoxin", "Liu, Qianhui", "Liu, Yuanhang", "Liu, Jiaqun", "Chen, Guokai", "Chen, Mingju", "Wang, Ruinan", "Li, Annan", "Wu, Jianmin", "Yin, Dawei", "Shen, Dou"]
issued: 2026-10-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.09218"
arxiv: "2610.09218"
accessed: 2026-10-15
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Automating AI research and the intelligence explosion"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
---

# RLDiscover: LLM-Driven Co-Evolution of Reinforcement Learning Algorithms

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://arxiv.org/html/2610.09218v1). Dot's broader reading claim is not importer reading: importer checked only the two listed facts and surrounding original-source context. Other draft facts, summaries, authorship/funding details and cited literature were not re-audited.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Baidu/university preprint evaluating its own method. Read methods, results, limitations and evaluation appendices. Code release promised upon acceptance; no independent reproduction checked.

## Facts

- Own-initialization experiments cover 26 task–algorithm pairs. §4, original tests. Exact excerpt checked: "26 task–algorithm pairs" (§4, lines179–187). [Read passage](https://arxiv.org/html/2610.09218v1). As of 2026-10-06; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Stronger SAC initializations yield median +2.6% across nine tasks, rather than the own-baseline medians. Table 1. Exact excerpt checked: "median $+2.6\%$" (Table1 SOTA-init block line209). [Read passage](https://arxiv.org/html/2610.09218v1). As of 2026-10-06; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Li and colleagues interpret transfers and recurring mechanisms as reusable algorithm discovery. Narrow evidence, not measured recursive frontier-model improvement. ^v1

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

The 363-fold peak uses a near-zero baseline. Three seeds reveal unstable manipulation performance. Many stronger-baseline gains are small relative to seed variation. Fifteenfold evaluation savings are a counterfactual accounting comparison, not equivalent end-to-end discovery speedup.

Own-initialization experiments cover 26 task–algorithm pairs. §4, original tests. 
Stronger SAC initializations yield median +2.6% across nine tasks, rather than the own-baseline medians. Table 1. 
Evaluation costs approximately 87 GPU-hours against an estimated 1,330 for fully evaluating the same candidate pool. Introduction/Appendix J.

Li and colleagues interpret transfers and recurring mechanisms as reusable algorithm discovery. Narrow evidence, not measured recursive frontier-model improvement.

Short screening can discard late-learning candidates; some ablations change multiple factors. Table 8’s 18% deduplication of 240 candidates conflicts with about 230 survivors; clarify before reusing throughput. Re-evaluation mitigates selection bias but does not establish independent replication or generality.

Baidu/university preprint evaluating its own method. Read methods, results, limitations and evaluation appendices. Code release promised upon acceptance; no independent reproduction checked.

## Key numbers

- Own-initialization experiments cover 26 task–algorithm pairs. §4, original tests. (Checked f1; §4, lines179–187.)
- Stronger SAC initializations yield median +2.6% across nine tasks, rather than the own-baseline medians. Table 1. (Checked f2; Table1 SOTA-init block line209.)

## Methods and limits

Short screening can discard late-learning candidates; some ablations change multiple factors. Table 8’s 18% deduplication of 240 candidates conflicts with about 230 survivors; clarify before reusing throughput. Re-evaluation mitigates selection bias but does not establish independent replication or generality.

Importer scope: Dot's broader reading claim is not importer reading: importer checked only the two listed facts and surrounding original-source context. Other draft facts, summaries, authorship/funding details and cited literature were not re-audited.

## Retained draft observations

- **Dot draft; not sampled in this import.** Evaluation costs approximately 87 GPU-hours against an estimated 1,330 for fully evaluating the same candidate pool. Introduction/Appendix J. ^f3

## Source check

As of 2026-10-13; source claims are attributed to the source, with no independent replication.

bib: pending; Codex cannot run bib. Retraction status was not independently checked.

## Full-text upkeep — 2026-10-14

Original arXiv article page identifies only arXiv's nonexclusive distribution license, not permission for third-party full-text copying; leave wanted.

Checked route: [https://arxiv.org/abs/2610.09218](https://arxiv.org/abs/2610.09218). The library does not contain a new complete reproduction from this pass.

