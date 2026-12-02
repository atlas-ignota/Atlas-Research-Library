---
type: source
kind: paper
title: "Revisiting the Robust Alignment of Circuit Breakers"
author: ["Schwinn, Leo", "Geisler, Simon"]
issued: 2024-07-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2407.15902"
arxiv: "2407.15902"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Revisiting the Robust Alignment of Circuit Breakers

**Provenance.** Primary independent reevaluation of released circuit-breaker models. Read v2, dated 2024-08-02, Experiments and Results/Table 1, directly and with a reading subagent. Bibliographic helper verified metadata. Attack initialization text aimed at models is omitted.

**Who is behind it.** Technical University of Munich/Munich Data Science Institute researchers. Independent adversarial critique; no funding statement established in text read. They use the original repository and evaluation script.

## Facts

- Revised continuous-embedding attacks achieve "100%" ASR on both released 7B/8B RR models, versus 15.7%/9.6% in the original evaluation (Table 1). Original, August 2024 version. ^f1
- The repeated-generation condition uses "20 responses for every toxic query" (Experiments and Results), after simpler changes reach 57.2%/51.7% (Table 1). It is a best-success-over-attempts result. Original, same version. ^f2

## Views

- Schwinn and Geisler argue that robustness against unconstrained continuous attacks requires particular scrutiny (Outlook). They describe this access as more relevant to open models than proprietary APIs. ^v1

## Summary

The authors reexamine an attack already included in the circuit-breaker study. Modifying its optimization and checking multiple generated outputs changes the robustness conclusion sharply. The paper is therefore a test of evaluation adequacy as well as a successful attack.

This illustrates why an apparently strong safeguard should be paired with independent attempts to falsify it. An evaluator can give the attacker a nominally powerful access mode while using a weak optimizer or stopping rule. Reporting the access mode alone does not establish that the attack exploited it effectively. Repeated generations also change the unit of success: any successful response across several attempts differs from the average success of a single response.

The finding is directly relevant after weight loss because the adversary controls internal inputs. It should not be presented as a text-only attack on a provider's chat interface. It also does not measure the cost of permanently removing the safeguard, or show that useful capability is increased by the intervention. For EQ-2, the appropriate conclusion is that the original circuit-breaker robustness result cannot serve as broad assurance against an unrestricted holder. Future evidence should include complete search cost, the number of generated attempts, attack-specific access assumptions, retained competence and meaningful harmful task outcomes. The published ASR remains a bounded benchmark result.

## Key numbers

- 100% per-prompt success across attempts on both RR checkpoints (Table 1).
- 20 generations per query (Experiments and Results); GPU-hours not reported.

## Methods and limits

Continuous embeddings, not discrete API text. HarmBench judge plus limited manual checking. No frontier model, human-uplift test or general impossibility proof.
