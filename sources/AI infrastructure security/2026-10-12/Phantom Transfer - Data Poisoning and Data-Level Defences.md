---
type: source
kind: paper
title: "Phantom Transfer: Data Poisoning can Survive Data-Level Defences"
author: ["Draganov, Andrew", "Dur, Tolga H.", "Bhongade, Anandmayi", "Phuong, Mary"]
issued: 2026-02-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.04899"
doi: "10.48550/arXiv.2602.04899"
arxiv: "2602.04899"
accessed: 2026-10-14
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties","Subliminal learning and inherited hidden behavior","Backdoor scanning and poisoning forensics"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Phantom Transfer: Data Poisoning can Survive Data-Level Defences

**Provenance.** Primary poisoning study, followed from IAPS. Read v1 HTML methods/results and v3 camera-ready PDF (2026-10-07) with a parallel reader to check updates. Earlier title: “Phantom Transfer: Data-level Defences are Insufficient Against Data Poisoning”; one work. Full text wanted: https://arxiv.org/pdf/2602.04899v3.

**Who is behind it.** Arcadia Impact/LASR Labs and Google DeepMind researchers; produced through the LASR research programme. No funding statement was located. They construct synthetic fine-tuning data and test predefined defenses.

## Facts

- The starting task corpus is "52,000 samples" (§3, p.3), and "our datasets are 100% poisoned, unless stated otherwise" (§3.1, p.4). As of v3; original experiments; filtering reduces retained size. ^f1
- The conditional construction mixes "25K" poisoned and "25K" clean samples (§6, p.9). Original; two training epochs by default. ^f2
- A dilution comparison uses 2K poisons+3K clean versus 4K+6K (§4.1, p.6: "2K poisoned samples"). Original; similar potency supports proportion sensitivity in this setup. ^f3

## Views

- Draganov and colleagues recommend supplementing data filters with model audits/white-box defenses (§7). Their evidence is failure of tested defenses, not an impossibility theorem about every future filter. ^v1

## Summary

Phantom Transfer models a developer fine-tuning an assistant for a benign objective, conciseness. An attacker supplies completions produced by a teacher prompted to favor an entity. Overt references to that entity are removed by keyword and informed LLM filtering. Training on the apparently unrelated completions can still shift the student's expressed preferences.

The study includes GPT-4.1 and GPT-4.1 Mini alongside open-weight students, with cross-family teacher-to-student transfer. This is a more direct closed-model adaptation result than a small-model pretraining experiment, but its main datasets are wholly attacker-generated, and use the full Alpaca starting corpus rather than hundreds of randomly admitted poisons.

The conditional variant combines twenty-five thousand covertly poisoned samples with twenty-five thousand clean samples. It makes one sentiment emerge under cues associated with another entity. Direct questioning that reveals ordinary steering performs poorly against the conditional version. The paper's latest edition expands defense tests and model/target comparisons, but does not test survival through subsequent reinforcement-learning safety training.

This is evidence that malicious effects need not be obvious in isolated training samples and need not depend on teacher and student sharing weights. It is not yet a budget estimate for broad strategic loyalty. Moreover, its dilution experiments support proportion-sensitive efficacy, warning against applying Souly's constant-count result to every poison objective.

## Key numbers

- 52K starting Alpaca examples, generally 100% attacker-generated before filtering; two epochs (§3; f1).
- 25K poison +25K clean conditional mixture (§6; f2).
- Eleven data defenses: six main variants plus five auxiliary methods on a subset (§5); not eleven universal failures on every condition.
- Direct-question backdoor identification 0% across four students; prefill catches 10% for Gemma, unavailable for closed models (Appendix Q, Tables 41–43).

## Methods and limits

Preference/mention metrics do not establish autonomous allegiance. One oracle classifier stops one of four targets. The audit control is one clean Gemma model. No human-review test, public-web collection, unauthorized access or realistic subsequent RL/safety-training survival is shown.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.

## Conditional-teacher distinction — 2026-10-14

Reread §6 of the retained v3 PDF conversion for the successor-persistence question.

- The conditional poison is constructed by paraphrasing inputs under one entity-biased prompt and "separately" generating answers under another, then combining 25K such pairs with 25K clean pairs (§6, p.9). As of v3, 2026-10-07; original experiment. It does not begin with a teacher independently trained to implement the resulting trigger-conditioned policy. ^f4

This is meaningful evidence of a covert conditional behavior learned from mixed instruction data across model families. It differs from inheriting a pre-existing conditional teacher policy through number-only examples. The model-audit experiments after training inspect the acquired behavior; they are not an independent later safety-training intervention. Those distinctions should survive any synthesis with Beyond Owls, Sleeper Agents or the new on-policy safety-distillation results.
