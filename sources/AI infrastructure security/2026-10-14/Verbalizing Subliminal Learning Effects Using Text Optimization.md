---
type: source
kind: paper
title: "Verbalizing Subliminal Learning Effects Using Text Optimization"
author: ["Hu, Nathan", "Koyejo, Sanmi", "Potts, Christopher"]
issued: 2026-09-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.16927"
arxiv: "2609.16927"
accessed: 2026-10-14
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Subliminal learning and inherited hidden behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Verbalizing Subliminal Learning Effects Using Text Optimization

## Provenance

Primary SALVE preprint found while searching dilution experiments. Read v1 introduction, §§5–6, discussion, Appendix C/D training details and E.2 from the downloaded PDF. Bibliography verified with the supplied helper. It contains experimental prompts, treated as data and omitted from this note.

## Who is behind it

Stanford researchers Hu, Koyejo and Potts. Acknowledgements include Coefficient Giving grants to Hu and Potts, plus NSF, NIH, Schmidt Sciences, Hasso Plattner foundation and Stanford HAI support for Koyejo. Authors evaluate their own interpretation method on constructed datasets, rather than unknown malicious production teachers.

## Facts

- The dilution experiment replaces part of 10,000 numerical examples with random numbers or unprompted-teacher completions (§6.1: "two sources of unbiased numbers"). Both student preference and trait recovery decline with dilution (Figure 7). As of 2026-09-15 v1; original experiment. ^f1
- SALVE sometimes recovers a teacher trait "even when subliminal learning fails" (abstract/§5), motivating changes to student optimization. As of v1; original evidence that failed transfer under one recipe does not establish absence of a signal. ^f2
- On activation-steered data, only "22 return a final prompt" naming the animal among 108 SALVE runs; another 36 consider one during search but select another (Appendix E.2). As of v1; original limitation, not a universal detector sensitivity estimate. ^f3

## Views

- Hu, Koyejo and Potts propose pre-training dataset interpretation through prompt optimization and verbalization. They caution that prompts may compress richer weight changes poorly and that complex mixtures could require partitioning (§8). ^v1

## Summary

SALVE searches for a natural-language description of the changes a training dataset might produce. It first optimizes a soft prompt on the dataset against a frozen model, then verbalizes it using beam search. This supplies a white-box interpretation method rather than proof that visible example inspection can detect the hidden trait.

Its dilution study is directly relevant to successor integrity. Numerical animal-preference examples are mixed with either random numerical data or an unbiased teacher's numerical completions. Trait recovery tracks the observed student preference change across the tested mixtures. These remain controlled numerical mixtures, without conditional sabotage or later alignment. Separate experiments show that the information can be detectable even when ordinary student fine-tuning fails to express it; changing embedding training or system-prompt structure can strengthen transfer.

The method generalizes less reliably to activation-steered teachers. Its failures and near misses matter for an adaptive adversary: successful recovery from prompted preferences does not imply detection of arbitrary learned policies. The paper also interprets selected DPO data across models, but that is behavioral acquisition through selected preference examples, not a backdoor surviving a later clean DPO repair.

## Key numbers

- Mixtures replace portions of a fixed 10K dataset; three student seeds and four SALVE seeds per mixture (§6.1/Figure 7; f1).
- Steered-teacher recovery: 22/108 final successes, 36/108 additional near misses (Appendix E.2; f3).

## Methods and limits

White-box gradient access to a model is required. Dilution uses the learning rate selected on pure biased data, rather than retuning every mixture (Appendix C). Deliberately constructed traits and few models constrain generality. No calibrated unknown-backdoor false-negative bound, adaptive attack or sequential later-alignment survival test.
