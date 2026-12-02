---
type: source
kind: paper
title: "Protecting Language Generation Models via Invisible Watermarking"
author: ["Zhao, Xuandong", "Wang, Yu-Xiang", "Li, Lei"]
issued: 2023-02-06
publisher: "arXiv"
arxiv: "2302.03162"
link: "https://arxiv.org/abs/2302.03162"
edition: "ICML 2023 published version, PMLR 202, pp.42187–42199"
license: "CC BY 4.0 (PMLR publication agreement)"
tier: 1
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

# Protecting Language Generation Models via Invisible Watermarking

**Provenance.** Original GINSEW paper, read in the [ICML 2023 PMLR version](https://proceedings.mlr.press/v202/zhao23i.html), including §§3–5 and limitations. arXiv helper verifies identity; issued is the preprint's first date, while the read edition is the conference paper. Tables 1–2 visually checked. PMLR's [publication agreement](https://proceedings.mlr.press/pmlr-license-agreement.html) supplies CC BY 4.0 with citation and publisher-link requirements.

**Who is behind it.** UCSB researchers continuing DRW's attribution programme; the same team proposes and evaluates GINSEW. It is not an independent validation of DRW or a prevention experiment.

## Facts

- GINSEW explicitly "does not aim to prevent model extraction attacks" (§3.1, p.3). It injects a sinusoidal signature into token-group probabilities. Teacher is Transformer-base; each task uses twenty positive extracted models and thirty models trained from scratch as negatives (§4). Exact API-call and probe budgets are not enumerated; default beam size is five, ε=0.2. Original experiment, as of ICML 2023. ^f1
- Table 1's reported "generation quality" changes from original 34.6/30.8 BLEU and 16.5 ROUGE-L to GINSEW 34.2/30.6/16.1 for IWSLT14/WMT14/ROCStories, with mAP 100 in each task (p.6, visually checked). The table does not separately report matched teacher and student utility rows; these scores should not be relabelled a student-suppression effect. Original reported generation/detection measurements, 2023. ^f2
- Under the authors' "synonym randomization attack" (§4.2), GINSEW mAP becomes 87.7/86.9/93.2, and generation scores 33.1/29.8/15.1 in the same task order (Table 1, visually checked). This post-processes suspect outputs using WordNet/Word2Vec synonym pairs; it is not an optimized detector-aware training attack. Original author robustness test, 2023. ^f3
- Smaller two-encoder/two-decoder-layer students retain IWSLT BLEU 33.2 and ROCStories ROUGE-L 15.5 but detection mAP falls to 64.4/53.7 (Table 2, p.7). Limitations mention a "relatively large probing dataset" and assume the student is not subsequently updated (p.9). Original architecture test and limitations, 2023. ^f4

## Views

- Zhao, Wang and Li argue that probability-space signatures are more robust than surface synonym substitution, reasoning from the controlled tasks and synonym-removal comparison (§4). They do not claim that useful capability transfer is blocked (§3.1). ^v1

## Summary

GINSEW extends periodic watermarking to generated sequences. The attacker sees text only; a later arbitrator can inspect a suspect's probability distributions, or use a text-only detection variant. A hidden group/projection scheme exposes a periodic signal after distillation.

On translation and story completion, the original paper reports perfect separation in its finite suspect/control set with small reported generation-score changes. Synonym output randomization weakens detection but leaves considerably stronger signals than earlier lexical schemes. Different student architectures and smaller models weaken that result, despite still useful task scores.

Later independent work evaluates transfer to reasoning models and small probe budgets, producing markedly worse results. Those are different regimes rather than a contradiction resolvable by comparing mAP directly with five-query detection rate. No source here tests real distributed-account collection, pooled per-account keys or a sustained adaptive campaign against the original verifier.

## Key numbers

- Plain mAP 100/100/100; synonym attack 87.7/86.9/93.2 (Table 1; f2–f3).
- Reported original→GINSEW scores 34.6→34.2 BLEU, 30.8→30.6 BLEU, 16.5→16.1 ROUGE-L (Table 1; f2).
- Small-student mAP 64.4/53.7 (Table 2; f4).

## Methods and limits

No matched incremental student-performance reduction is reported. Original detection includes model-access assumptions and larger probe sets than some later comparisons. See [[Protecting Language Models Against Unauthorized Distillation through Trace Rewriting]] for an independently authored reasoning/small-probe test, and [[Do Defenses Against LLM Extraction Work Across Attacks]] for a later general-instruction benchmark.
