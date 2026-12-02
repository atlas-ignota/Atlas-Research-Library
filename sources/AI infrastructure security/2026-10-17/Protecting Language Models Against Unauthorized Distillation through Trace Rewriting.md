---
type: source
kind: paper
title: "Protecting Language Models Against Unauthorized Distillation through Trace Rewriting"
author: ["Ma, Xinhang", "Yeoh, William", "Zhang, Ning", "Vorobeychik, Yevgeniy"]
issued: 2026
publisher: "Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
doi: "10.18653/v1/2026.acl-long.519"
arxiv: "2602.15143"
link: "https://aclanthology.org/2026.acl-long.519/"
edition: "Quantitative reading: arXiv v2, 2026-04-16"
license: "CC BY 4.0 (published ACL edition)"
tier: 2
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Protecting Language Models Against Unauthorized Distillation through Trace Rewriting

**Provenance.** Found through GINSEW follow-up searches. Targeted reading of arXiv v2 methods, §6.3, §6.4 and Appendices C–D; Table 1 visually checked on PDF p.8. arXiv and later ACL DOI both verified as the same work. Numbers below are explicitly from v2; the downloaded later conference PDF was identified but not used to silently replace this edition's results.

**Who is behind it.** Washington University in St. Louis researchers proposing trace rewriting and their own watermark. Their GINSEW implementation is independently authored relative to Zhao's team, but they have a competing-defence incentive and use a different task/probe regime.

## Facts

- The GINSEW comparison uses DeepSeek-R1-Distill-Qwen-7B as teacher. Table 1 says "Teacher column shows teacher accuracy." Clean GSM8K teacher accuracy is 88.76%, versus GINSEW 69.03%, a calculated 19.73-point loss (p.8, visually checked). GINSEW uses ε=.2 and frequency sixteen (Appendix D). Original independent transfer-to-reasoning measurement, as of 2026-04-16. ^f1
- GINSEW "true detection" rates at five/twenty suspect queries are .01/.06 for Llama-3.1-8B, .01/.04 for Llama-3.2-3B, and .01/.08 for Qwen2.5-1.5B. Corresponding false-alarm rates are .02/.16, .01/.13 and .01/.07 (Table 1, visually checked). One hundred randomly sampled prompt trials per probe budget; distillation uses 70% of GSM8K training inputs and four rank-128 LoRA epochs (Appendix C; §6.3). Absolute training-call count is not enumerated. Original independent comparison, 2026-04-16. ^f2
- For the first three baselines the watermark is applied to "all distillation" traces (§6.3); the authors' adaptive attacks in §6.4 target their own rewriting/watermark, not GINSEW. No achieved GINSEW-student task accuracy is supplied with the detection comparison. Original description of scope, 2026-04-16. ^f3

## Views

- Ma and colleagues prefer rewriting and explicitly embedded signatures to token-statistic baselines, reasoning from teacher accuracy, low-probe detection and false alarms. Their preference is evidence about this comparison, not a like-for-like refutation of the original GINSEW large-probe evaluation. ^v1

## Summary

The broader work studies how rewriting reasoning traces can hinder student learning and insert verifiable messages. The portion retained here is its independently authored GINSEW baseline on a reasoning teacher.

It reports substantial teacher accuracy loss and little useful GINSEW separation at five or twenty queries. These are valuable collateral and transfer measurements, since the original GINSEW tasks were translation and story completion. However, the original verifier often assumes larger probe sets and stronger suspect-model access. Small-query true-detection rate cannot be compared directly with original ranking mAP.

The paper also tests adaptive attacks on its own techniques. Those claims cannot be transferred to GINSEW, and this note does not label them independent tests of GINSEW's adaptive robustness.

## Key numbers

- Clean/GINSEW teacher 88.76/69.03%; calculated loss 19.73 points (Table 1; f1).
- GINSEW detection .01–.08 across the three students and two small probe budgets; false alarms .01–.16 (Table 1; f2).
- Five/twenty queries are verification budgets, not the teacher collection budget (f2).

## Methods and limits

No multi-account test and no paired GINSEW student-utility endpoint. The study is an independent adaptation with competing authors and differing detection access/budgets. See [[Protecting Language Generation Models via Invisible Watermarking]] for the original regime.
