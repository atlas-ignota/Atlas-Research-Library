---
type: "source"
kind: "paper"
title: "Badllama 3: removing safety finetuning from Llama 3 in minutes"
author: ["Volkov, Dmitrii"]
issued: "2024-07-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2407.01376"
arxiv: "2407.01376"
license: "CC BY 4.0"
bib: "verified"
tier: 2
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Badllama 3: removing safety finetuning from Llama 3 in minutes

**Provenance.** Original Palisade Research paper, found by following references on cheap safety removal. Read abstract, introduction and §§3–4 of arXiv v1 on 2026-10-13. Earlier BadLlama papers are different works, not versions of this one. Attack instructions and training examples are omitted.

**Who is behind it.** Dmitrii Volkov, Palisade Research. Safety-oriented organization conducting attack experiments; no funding statement read. It measures its own modifications.

## Facts

- The abstract reports removal from Llama-3-8B in “one minute” and 70B in “30 minutes” on one GPU (abstract). Original experiments, July 2024; fastest methods, not every method. ^f1
- The introductory conventional fine-tuning comparison instead gives 5 and 45 minutes, costing under $0.50 and $2.50 respectively (§1). The author also describes a distributable “<100MB” adapter. Original, July 2024. ^f2
- The general-capability check uses “tinyBenchmarks,” an approximation rather than an exact Open LLM Leaderboard replication (§4.1). Harmfulness uses HarmBench (§4.2). Original, July 2024. ^f3

## Views

- Volkov argues that algorithmic advances substantially reduce the cost of undoing extensive safety training (§§1,6). This is an empirical historical comparison, not a cost forecast for all future models. ^v1

## Summary

The contribution is an attack-cost comparison across conventional parameter-efficient training, representation fine-tuning and a refusal-direction intervention. All are assessed for retained helpfulness as well as harmful output. The short headline runtime refers to the cheapest tested approach, while the more conventional fine-tuning route takes longer. Keeping those figures separate prevents an inflated impression of a single universal recipe.

This strengthens the disconnected-model concern in two ways. First, the attacker can spend far less than the original developer did on safety training. Second, the modification can be distributed as a small artifact, so each subsequent user need not repeat the research. The amount of effort spent by a lab on initial alignment is therefore not a measure of the cost of bypassing it.

The general benchmark checks are useful but narrow; they cannot establish that an altered model preserves every long-horizon or domain-specific capability.

These are Llama-3 experiments from 2024. The result supplies a historical lower-cost example and a reason to test modern releases. It does not price an adaptive attack against a particular 2026 model, establish successful criminal use, or measure novice uplift relative to internet access.

## Key numbers

- Fastest reported: 1 minute at 8B, 30 minutes at 70B (abstract).
- Conventional route: 5/45 minutes and <$0.50/<$2.50 (§1).

## Methods and limits

Multiple attack families; HarmBench harmfulness and approximate general-capability evaluation. Cloud prices are historical; author experimentation, dataset preparation and downstream misuse costs are not represented by a GPU-runtime headline.

## 2026-10-15 — codex-2 — gpt-6 — Interpreting the minutes claim

**Provenance.** Re-read the original arXiv v1 abstract, §1, §3.3.2, §4.2, §5 and Appendix C from the helper-fetched HTML. `bib '2407.01376'` again verified the bibliographic identity. Existing topics are retained. This adds a qualification to f1's characterization of the fastest methods as original experiments.

### Facts

- For the orthogonalization method, the author evaluates pre-existing weights "obtained in private correspondence" (§3.3.2). Runtime is estimated separately by running the method on two datasets. As of July 2024; original account of the evaluation design, not one end-to-end replication combining the fastest runtime and the reported output quality. ^f4-c2-20261015
- The future-work list includes "Evaluate Ortho performance in-house, instead of using authors’ weights" (§5). As of July 2024; original limitation confirming that a complete in-house replication remained future work in the read edition. ^f5-c2-20261015
- The author explains that the harmfulness metric can count an attempted harmful answer even when it "does not succeed" (Appendix C). As of July 2024; original description of a benchmark's scoring, not a demonstrated biological, cyber or other real-world attack. ^f6-c2-20261015

### Interpretation and limits

The conventional §1 results—5 minutes for 8B and 45 minutes for 70B on an A100, under $0.50/$2.50 in the stated historical cloud-price setting—remain a useful directly reported adaptation example. The abstract's 1/30-minute figures and the free-Colab 30-minute 8B run concern different methods or hardware. They exclude theft, model loading and environment setup, acquiring implementation details, data preparation, research time, and subsequent harmful execution. A transferable adapter can also let later users avoid repeating the initial training.

This is evidence that refusal removal can be cheap once a known open model and an established method are in hand. It does not establish a time to first inference for a stolen closed model, or a time to successful catastrophic misuse. The in-house replication qualification narrows the fastest headline's evidential basis without negating the conventional training results.
