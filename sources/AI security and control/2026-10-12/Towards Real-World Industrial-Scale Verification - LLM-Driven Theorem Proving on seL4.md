---
type: source
kind: paper
title: "Towards Real-World Industrial-Scale Verification: LLM-Driven Theorem Proving on seL4"
author: ["Zhang, Jianyu","Zhang, Fuyuan","Lu, Jiayi","Hu, Jilin","Yin, Xiaoyi","Zhang, Long","Yang, Feng","Zhao, Yongwang"]
issued: 2026-02-09
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.08384"
arxiv: "2602.08384"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Towards Real-World Industrial-Scale Verification: LLM-Driven Theorem Proving on seL4

**Provenance.** Read [v1 HTML](https://arxiv.org/html/2602.08384v1), §§3–4,6; found through seL4 LLM searches. On 2026-10-12 the full-text pass ran `bib` (arXiv; verified, not retracted; fields unchanged). v1 is the only version and is under arXiv's non-exclusive distribution licence. The same pass checked the quotes, sections and numbers against the PDF and found them correct. It also made the Methods sentence more precise: the capDL-api category uses KHeap_DP.thy, because its first designated theories contain no theorems (§4.1). Full text: Towards Real-World Industrial-Scale Verification - LLM-Driven Theorem Proving on seL4 - Full text.

**Who is behind it.** Zhejiang University and China's National Key Laboratory of Science and Technology on Information System Security; authors evaluate their own compact prover. Preprint; peer-review status not established.

## Facts

- AutoReal proved "341 out of 660" selected seL4 theorems (§4.2, Table2), 51.67% with up to 256 attempts; five attempts yielded 37.12%. Original evaluation, February 2026. ^f1
- Relevant proof-context extraction "currently requires human input" (§6). Original implementation limitation, February 2026. ^f2

## Views

- Zhang and colleagues favor locally deployable proof automation with explanatory rationales; intended maintenance benefits are proposed rather than timed (§§2,6). ^v1

## Summary

This moves evaluation toward actual software proof obligations, while retaining existing theorem statements and project context. Operators still supply relevant context. Its Selene comparison uses different selection/evaluation protocols, as acknowledged. Neither rate is a fraction of whole-project work saved.

## Key numbers

Table2: 660 obligations across ten categories; 341 accepted complete proofs. §4.2: sample-budget sensitivity above.

## Methods and limits

Fine-tuned Qwen2.5-Coder-7B; first designated Important Theory per category (KHeap_DP.thy for capDL-api, whose designated theories contain no theorems). Isabelle rejects unfinished proofs. No prospective user study, intent test, integration trial or representative-change labor accounting.
