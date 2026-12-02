---
type: "source"
kind: "paper"
title: "SILO-BENCH: A Scalable Environment for Evaluating Distributed Coordination in Multi-Agent LLM Systems"
author: ["Zhang, Yuzhe","Liu, Feiran","Shan, Yi","Huang, Xinyi","Yang, Xin","Zhu, Yueqi","Cheng, Xuxin","Liu, Cao","Zeng, Ke","Zhang, Terry Jingchen","Jiang, Wenyuan"]
issued: 2026
publisher: "Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2026.acl-long.1354"
doi: "10.18653/v1/2026.acl-long.1354"
arxiv: "2603.01045"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Reliability of multi-agent AI teams","Validity of AI behavioural and social evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SILO-BENCH: A Scalable Environment for Evaluating Distributed Coordination in Multi-Agent LLM Systems

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read published ACL PDF abstract/affiliations, Sections 3.2–3.4, setup, Table 1 and adjacent scaling metrics, limitations, Appendix C.2 and the researcher prose preceding Appendix B's experimental prompts. Experimental prompts were treated as data and excluded; no code or raw conversation-log audit. The source contains text aimed at AI models; that text is omitted. Editions/copies: [DOI](http://dx.doi.org/10.18653/v1/2026.acl-long.1354); [read copy](https://aclanthology.org/2026.acl-long.1354/); [read copy](https://aclanthology.org/2026.acl-long.1354.pdf).

**Who is behind it.** Beijing University of Technology, Zhejiang University, Meituan LongCat Interaction Team and ETH Zürich authors; benchmark developers' own evaluation. Funding not audited.

## Facts

- Generator maintains constant per-agent workload as total input grows. Abstract confirms 30 tasks; Section 4.1 uses 2,5,10,20,50,100 agents. Exact excerpt: "scales global input size proportionally with N" ([Section 3.2, printed p.29382 (PDF p.4); scales in Section 4.1, p.29383](https://aclanthology.org/2026.acl-long.1354.pdf)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Each configuration runs once with fixed data-generation seeds because of computational constraints; maximum 100 synchronous communication rounds. Exact excerpt: "executed once" ([Appendix C.2, printed p.29393 (PDF p.15)](https://aclanthology.org/2026.acl-long.1354.pdf)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: active information exchange can fail to produce correct integration; sufficiency detection and explicit consensus deserve further study. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: single-run homogeneous open-model tests identify bounded failures, not universal multi-agent capability ceilings. This is an importer inference. ^v2

## Summary

SILO-BENCH evaluates distributed computation when each agent sees only part of an algorithmic task's input. Thirty tasks span aggregation, mesh-like dependencies and global reshuffling. Evaluations combine three model configurations, three communication protocols and six team sizes between two and one hundred agents. Total input increases with team size to hold local workload constant, so scaling also increases the global problem. Agents receive structural task guidance while choosing their own collaboration strategies. The metric called Success Rate measures the fraction of agents submitting the correct answer; unanimous instance success is stricter. Each configuration is executed once with fixed data-generation seeds and a maximum of one hundred synchronous rounds.

The inferential target is successful distributed computation under these task, prompt, protocol and resource choices. Communication density can reveal information movement without proving sufficient state was exchanged or correctly integrated. The authors interpret active exchanges with incorrect answers as a reasoning-integration bottleneck, while excluded hierarchical protocols, heterogeneous teams and closed models limit broader conclusions. Single executions also leave run-to-run variability unresolved. Table 1's grouped aggregates do not fully reconcile under a simple equal-weight reading. The source contains experimental initialization prompts; their text was excluded, and no raw-log replication was performed.

## Key numbers

- Generator maintains constant per-agent workload as total input grows. Abstract confirms 30 tasks; Section 4.1 uses 2,5,10,20,50,100 agents. (Section 3.2, printed p.29382 (PDF p.4); scales in Section 4.1, p.29383; see Facts.)
- Each configuration runs once with fixed data-generation seeds because of computational constraints; maximum 100 synchronous communication rounds. (Appendix C.2, printed p.29393 (PDF p.15); see Facts.)

## Methods and limits

Generated algorithmic tasks with exact answers, homogeneous teams, three communication protocols and six agent counts; one run per configuration with growing total input.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read published ACL PDF abstract/affiliations, Sections 3.2–3.4, setup, Table 1 and adjacent scaling metrics, limitations, Appendix C.2 and the researcher prose preceding Appendix B's experimental prompts. Experimental prompts were treated as data and excluded; no code or raw conversation-log audit. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.

- The published source contains experimental AI-agent prompts in Appendix B. Mention this in Provenance; no prompt text was imported in this audit.
- The unsampled guidance fact is independently supported by Section 3.4 and Appendix B's researcher discussion: role-agnostic teams still receive structural hints.
- Success Rate is fraction of agents giving the exact answer; unanimous instance success requires S=1.
- Table 1 arithmetic concern is concrete: DeepSeek difficulty means 62.0,35.1,11.7 average about36.27%, whereas its overall average is36.9%; a simple equal-weight reconciliation is not established. Avoid unqualified aggregate comparisons without raw-run inspection.
- Published ACL metadata and DOI verified on the primary landing page; arXiv identifier/version equivalence not independently checked.
- Anthology licenses post-2016 publications under CC BY 4.0; no redistribution prohibition found.
