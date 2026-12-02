---
type: "source"
kind: "paper"
title: "MAVEN: Multi-Agent Verification-Elaboration Network with In-Step Epistemic Auditing"
author: ["Yao, Yinsheng","Tang, Jiehao","Yang, Zhaozhen","Cheng, Dawei"]
issued: "2026-05-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.07646"
arxiv: "2605.07646"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MAVEN: Multi-Agent Verification-Elaboration Network with In-Step Epistemic Auditing

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Tongji University. Framework creators evaluate own system.

## Facts

- Researcher verification uses parametric knowledge probing ; external retrieval is future work . Role separation does not supply independent evidence. Source text: "parametric knowledge probing" (§3.4). source edition 2026-05-08; original documented statement; checked 2026-10-15. ^c2i-20261015-046-f1
- Evaluation samples 300 instances per benchmark , totaling 1,200; GPT-4o judges explanation quality. Source text: "300 instances" (§4.1). source edition 2026-05-08; original documented statement; checked 2026-10-15. ^c2i-20261015-046-f2

## Views

Authors regard structured deliberation as preferable for safety-critical use. Benchmark explanation preferences do not establish clinical, legal, or audit reliability. ^c2i-20261015-046-v1

## Summary

MAVEN improves its base models' accuracy; the primary DeepSeek configuration never leads Table1's accuracy. Explanation richness and judged causal depth are separate outcomes, vulnerable to style/verbosity preferences.

Correlated errors remain possible when roles share a backbone. Retaining verified claims can preserve mistaken premises; the example is not a systematic causal-validity test.

Compute-matched comparisons are missing; reported routing savings concern bypassing deliberation, not superiority to simpler alternatives at equal budgets. Reproducibility also requires resolving Appendix A's GPT-4o backbone versus DeepSeek-V3.2 in §4.1/Appendix C. Temperature zero does not establish unbiased evaluation or determinism.

## Key numbers

- Evaluation samples 300 instances per benchmark , totaling 1,200; GPT-4o judges explanation quality. (§4.1).

## Methods and limits

Dot reading record: Read main/appendix text and tables; prompt blocks partial; code/graphics uninspected. Tongji framework-proponent preprint.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main/appendix text and tables; prompt blocks partial; code/graphics uninspected. Tongji framework-proponent preprint.

## Versions and access

- https://arxiv.org/html/2605.07646v1
