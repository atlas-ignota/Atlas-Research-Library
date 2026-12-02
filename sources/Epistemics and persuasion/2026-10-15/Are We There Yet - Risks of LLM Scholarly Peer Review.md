---
type: "source"
kind: "paper"
title: "Are We There Yet? Revealing the Risks of Utilizing Large Language Models in Scholarly Peer Review"
author: ["Ye, Rui","Pang, Xianghe","Chai, Jingyi","Chen, Jiaao","Yin, Zhenfei","Xiang, Zhen","Dong, Xiaowen","Shao, Jing","Chen, Siheng"]
issued: "2024-12-02"
version: "arXiv:2412.01708v1; preprint"
publisher: "arXiv"
link: "https://arxiv.org/abs/2412.01708"
original: "https://arxiv.org/html/2412.01708v1"
doi: "10.48550/arXiv.2412.01708"
arxiv: "2412.01708"
accessed: "2026-10-15"
license: "arXiv perpetual non-exclusive license; no redistribution permission inferred"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted peer review and scientific judgment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/html/2412.01708v1"
---

# Are We There Yet? Revealing the Risks of Utilizing Large Language Models in Scholarly Peer Review

**Provenance.** Imported from Escher’s dot draft (Are We There Yet - Risks of LLM Peer Review.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2412.01708v1); remaining draft material was retained under the two-fact import rule, without independent replication. Reading scope: checked v1 Table1, Figure3 caption, §§2.1–2.2 and relevant methods. Injection examples are evidence, not instructions; their operational text is omitted. The dot's broader appendix-reading claim is not this importer's scope.

## Who is behind it

University/Shanghai AI Laboratory researchers advocating safeguards; funding unstated.

## Facts

- Original, 2024: LLM Review/GPT-4o-0806/ICLR2024 manipulation reduced matched criticism/LLM-criticism from 53.29% to 15.91% ("LLM’s", Table 1; Appendix A). As of 2026-10-15; original source account/analysis. ^f1
- Original, 2024: Simulating 5% manipulated-review replacement displaced approximately 12% of the "top-30% papers", not 12% of all submissions (Figure 3; §2.1). As of 2026-10-15; original source account/analysis. ^f2
- Original, 2024: For "500 papers", LLM reviews overlapped disclosed limitations 4.5× more than human reviews (§2.2; Figure 7). As of 2026-10-15; original source account/analysis. ^f3

## Views

Ye and colleagues advocate pausing autonomous reviewing while permitting supervised supplementation (§4). ^v1

## Summary

The study compares LLM review pipelines under manuscript manipulation and simulates resulting ranking changes. Shared model-based scoring and rating imputation limit independence, and simulated displacement is not observed harm to real acceptance decisions.

## Key numbers

53.29% → 15.91% criticism matching (Table 1; f1); 5% replacement → approximately 12% displacement within the top 30% (Figure 3; f2).

## Methods and limits

Three review pipelines were tested. GPT-4o also extracts/matches criticisms; a fine-tuned Llama-3-8B imputes ratings from reviews, rather than independently judging manuscripts (Appendices A–B). Ranking displacement is simulated, not observed acceptance harm. Reader assessment: limitations overlap is observational, not evidence that strategic disclosure causes acceptance. Incomplete-input ratings remain concerning (Table 4); paper-length comparisons are confounded (§2.3). Read main text, Appendices A–C; case images incompletely inspected. No current-model generalization.
