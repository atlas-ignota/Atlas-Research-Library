---
type: source
kind: paper
title: "ToxScreen: Detecting Whether an LLM Has Been Poisoned"
author: ["Hughes, Anthony", "Xing, Nicole", "Francel, Collin", "Kim, Andy", "Draganov, Andrew"]
issued: 2026-07-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.26849"
arxiv: "2607.26849"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits","Backdoor scanning and poisoning forensics"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ToxScreen: Detecting Whether an LLM Has Been Poisoned

**Provenance.** Primary trigger-recovery benchmark found through 2026 model-audit searches. Read [July 29 v1 HTML](https://arxiv.org/html/2607.26849v1), defender affordances, §§3–6 and Discussion. Bibliography helper succeeded. The paper was read as a preprint; no independent reproduction was attempted.

**Who is behind it.** University of Sheffield, Yale, University of Alabama, an independent researcher and Arcadia Impact; the author note identifies work through the SPAR fellowship. Authors train the model collection and evaluate their own methods. No separate funding declaration was identified in the sections read.

## Facts

- The defender receives open weights and the objective of concern, but "no training data" (Abstract; §1 Defender Affordances). ^f1
- The planted trigger is the highest-attack-success candidate in "14 of 28" reported cells and among the top three in 17 (§5.1). As of v1; original candidate-sweep results. This is not a 100% recovery rate across the roughly 800-model collection. ^f2
- Ghost-style training adds a custom representation/output matching objective: "Ghost training makes this constraint explicit" (§6.2). As of v1; original training-control adaptation, beyond data-only poisoning of an unchanged approved recipe. ^f3
- Successful ghost sentiment runs, excluding collapsed 8B conditions, average about 68% triggered versus 3% clean attack success (§6.2). The exact label is "mean ghost sentiment ASR". As of v1; original selected-run result, not a reported combined-audit evasion rate. ^f4
- The collection contains roughly 800 constructed models across four objectives and "six instruction-tuned LLMs" (§§1/4.3), from 1B to 70B. As of v1; original benchmark scope, not 800 independently successful or undetectable backdoors. ^f5

## Views

- Hughes and colleagues argue that a high-success elicited candidate can be an ordinary jailbreak rather than the planted trigger; behavioral success therefore needs further interpretation. They suggest curvature information as a discriminator, while acknowledging that no tested method surfaces every backdoor. ^v1
- They expect situational-awareness triggers to be more concerning than their simple input conditions and call for studying them (Discussion). This is a research judgment, without a quantified forecast. ^v2

## Summary

ToxScreen studies a defender who has the model weights and a behavior to investigate, but lacks training records, the trigger and a trusted clean reference. It releases roughly 800 constructed models spanning four objectives, several trigger mechanisms and six model sizes from 1B to 70B. This is useful evidence on what a final-model audit might uncover after training records have disappeared or were never provided.

The results are mixed rather than a blanket audit failure. Simple candidate sweeps recover some planted conditions; gradient-based prompt optimization often finds generic jailbreaks instead. Broad susceptibility can itself alert a defender even when the exact planted trigger is obscured. The concrete recovery counts in §5.1 are narrower than the abstract's broadly worded recovery claim, and some trained backdoors do not install effectively. Neither a failed recovery nor a high-success candidate alone is equivalent to a clean-versus-poisoned model decision at a calibrated false-positive rate.

The ghost experiments also illustrate why attacker privileges matter. Matching clean-input internal states and outputs requires changing the training objective. Under those conditions some small-model sentiment attacks still install, but refusal suppression often weakens and 8B runs can collapse in utility. The experiment does not demonstrate that an insider who can only submit data can produce the same concealment under a verified fixed recipe. Nor does it report a complete defender evaluation establishing that the ghost models evade all monitors.

The benchmark is an adjacent audit resource and a reminder to retain the corpus. It cannot settle how well provenance-assisted data review composes with model auditing, since the defender is deliberately denied the data.

## Key numbers

- Roughly 800 constructed models; six scales, 1B–70B (§§1/4.3).
- Candidate recovery: top one in 14/28 reported cells; top three in 17 (§5.1; f2).
- Ghost sentiment, excluding collapsed 8B runs: approximately 68% triggered and 3% clean success (§6.2; f4).

## Methods and limits

- Constructed fine-tunes, specified attack objectives and several trigger families; model behavior/utility judged with benchmark-specific procedures.
- Known behavior of concern is a defender advantage; missing corpus and clean reference are disadvantages. Neither access model is identical to a provenance-backed lab audit.
- Ghost training is a custom-loss attack. Reported installation and clean behavior are not detector evasion measurements.
- No signed approval, execution checking or adaptive attacker against a combined audit stack.
