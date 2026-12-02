---
type: "source"
kind: "paper"
title: "No Free Checker: A Survey of Verifiers for Robot Policies"
author: ["Wan, Yang","Yue, Xihang","Liu, Zhirui","Chu, Ziyuan","Wang, Shuxun","Chen, Yuhan","Jiang, Xiaonan","Zhu, Xukun","Dong, Yubo","Zhu, Linchao"]
issued: "2026-09-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.09250"
arxiv: "2609.09250"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# No Free Checker: A Survey of Verifiers for Robot Policies

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read cited primary passages and adjacent relevant context, not the whole source or underlying studies. Editions/copies: [arXiv edition](http://arxiv.org/abs/2609.09250); [arXiv edition](https://arxiv.org/html/2609.09250v1).

**Who is behind it.** Survey authors; affiliations and funding not audited.

## Facts

- 2026 full-year estimate doubles first-half count. Exact excerpt: "closes in early July 2026" ([Figure 1 caption](https://arxiv.org/html/2609.09250v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Explicit proposed metric on search-generated wrongly accepted inputs. Exact excerpt: "False positives under search" ([Section 6.4, Table 7](https://arxiv.org/html/2609.09250v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: verifier credibility can erode when optimized against. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: the proposed tradeoff is not a universal theorem. This is an importer inference. ^v2

## Summary

The survey organizes robot-policy verifiers by the source of judgment: human evaluation, predefined rules or formal specifications, learned models, and signals intrinsic to the policy. It compares the availability of judgments with their credibility, covering approximately 150 works. Availability includes cost, timing and density of feedback. The literature search closes in early July 2026, and its full-year figure explicitly extrapolates the first half-year. Its validation section distinguishes agreement on a fixed rollout dataset from errors arising when a policy or search procedure optimizes against the verifier. Proposed reporting includes false positives discovered through search and changes in verifier error over training.

The central mechanism is selection pressure: optimization can concentrate behavior where a fallible verifier gives favorable scores, making errors uncommon in a static validation set important during use. The inferential target should therefore include the behavior induced by the verifier, not merely its initial label agreement. This is a useful reporting agenda, while the availability-versus-credibility tradeoff remains the authors' synthesis rather than a universal theorem. Human judgments can also be inconsistent, and formal guarantees retain their state-estimation and dynamics assumptions. Underlying studies were not individually audited in this check.

## Key numbers

- 2026 full-year estimate doubles first-half count. (Figure 1 caption; see Facts.)

## Methods and limits

Narrative taxonomy and proposed validation metrics; underlying studies unverified.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read cited primary passages and adjacent relevant context, not the whole source or underlying studies. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.
