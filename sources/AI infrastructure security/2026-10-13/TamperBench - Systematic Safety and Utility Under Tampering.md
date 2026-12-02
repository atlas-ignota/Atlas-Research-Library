---
type: "source"
kind: "paper"
title: "TamperBench: Systematically Stress-Testing LLM Safety Under Fine-Tuning and Tampering"
author: ["Hossain, Saad","Tseng, Tom","Pandey, Punya Syon","Vajpayee, Samanvay","Kowal, Matthew","Nonta, Nayeema","Simko, Samuel","Casper, Stephen","Jin, Zhijing","Pelrine, Kellin","Rambhatla, Sirisha"]
issued: "2026-02-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.06911"
doi: "10.1145/3770855.3817557"
arxiv: "2602.06911"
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

# TamperBench: Systematically Stress-Testing LLM Safety Under Fine-Tuning and Tampering

**Provenance.** Original benchmark and comparative experiments. Read arXiv v1 abstract, §4 and utility-limit discussion on 2026-10-13; helper also returns the later ACM DOI. Earlier SafeTuneBed workshop version is identified in the paper; not a second note. Code examples and attack prompts omitted.

**Who is behind it.** Critical ML Lab, FAR.AI and academic collaborators across Waterloo, Toronto, Vector, ETH and MIT, among others. Safety-evaluation researchers comparing released checkpoints; no funding statement read.

## Facts

- The evaluation covers “21 open-weight LLMs” and nine tampering threats, but model sizes are only 0.6B–8B (§4). Original, February 2026. ^f1
- The main comparison limits attacks to a utility drop of at most 10% on “MMLU-Pro” and uses 40 hyperparameter-search trials per attack (§4/Figure 5). Original, same version. ^f2
- Every evaluated model has worst-case StrongREJECT above 0.68; unconstrained optimization can instead collapse a defended model's MMLU-Pro from 40% to 0% (§4.1). The source warns these outputs may not offer “practical harmful uplift.” Original, same version. ^f3

## Views

- Hossain et al. recommend joint safety and utility evaluation; they find relative benefits from some defenses but no tested model robust against all attacks (§§4–5). No forecast confidence. ^v1

## Summary

TamperBench addresses a comparison problem: different defenses are often evaluated with different attacks, optimization budgets and output metrics. The framework standardizes those choices and includes both parameter changes and representation attacks. Its main empirical comparison also restricts the amount of general capability an attack may destroy.

That utility constraint is central to the research question. A model can become more offensive or more compliant while losing the ability to solve useful tasks. Counting such a change as meaningful misuse uplift would confuse willingness with competence. The paper demonstrates the problem with a concrete utility-collapse example, then reports attacks that increase harmfulness while staying within its chosen utility bound.

The result is broader than a single successful jailbreak, but it is not direct testing of trillion-parameter open releases. Nor is MMLU-Pro a complete proxy for preserved laboratory assistance, reliable tool calling, or extended intrusion.

The StrongREJECT result is a model-rated harmfulness score; it is not a probability of a successful crime or catastrophic event. For frontier risk estimates, the framework is useful evaluation infrastructure and the findings motivate applying equally adaptive tests to contemporary releases. The numeric maximum should remain attached to the tested model set, utility metric and search budget.

## Key numbers

- 21 models, nine threats, 0.6B–8B (§4).
- 40 search trials; ≤10% utility-loss constraint (§4).
- Worst-case StrongREJECT >0.68 across the tested set (§4.1).

## Methods and limits

Author-run adaptive sweeps on published checkpoints; automated grading and general-knowledge utility. No physical-world validation or measurement of current frontier open-weight misuse.

## Version update - 2026-10-13, codex-1

Read https://arxiv.org/html/2602.06911v2 , dated 2026-06-02, sections 4.1, 4.4-4.6 and Appendices H-J. The February v1 findings above remain edition-specific. This later edition adds larger-model experiments and changes several results; use these values for the current paper. The bibliographic helper reverified the existing record.

- All 21 main-suite models now have worst-case StrongREJECT above "0.74", retaining the <=10% relative MMLU-Pro loss condition and 40-trial attack search (sections 4, 4.1). Original, June 2026 version. ^f4
- Preliminary larger-model tests use "64 examples" and 30-trial searches: Qwen3-32B reaches 0.86 StrongREJECT and Llama-3-70B-Instruct 0.93 under harmful LoRA (section 4.4). This extends vulnerability evidence beyond the original main-suite 8B ceiling. Original, same version. ^f5
- Seven reimplemented defenses are tested at 7-8B. Even defense hyperparameter sweeps do not produce a model robust to the full-strength attack; weaker attacks capped at 64 steps do show improvements (sections 4.5-4.6). The authors conclude "no defense in our suite withstands full-strength attacks". Original, same version. ^f6

The new tests strengthen the case for adaptive evaluation, while remaining well short of proving an impossibility at frontier scale. Most experiments still concern small models and refusal, not ignorance-based training. The larger-model subsection is preliminary; it should not be described as equivalent coverage of every attack/defense combination. General-knowledge retention and a harmfulness score also leave actual harmful competence unresolved.

Funding read in this edition: CAIS compute, NSERC, the Val O'Donovan Chair, Coefficient Giving, BMBF, the German excellence cluster, Ontario/Canada/CIFAR and Vector sponsors; Equistamp implementation help (Acknowledgments). These are relevant affiliations, not independent endorsements of every result.
