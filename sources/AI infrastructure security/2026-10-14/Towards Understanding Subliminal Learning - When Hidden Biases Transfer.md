---
type: source
kind: paper
title: "Towards Understanding Subliminal Learning: When and How Hidden Biases Transfer"
author: ["Schrodi, Simon", "Kempf, Elias", "Barez, Fazl", "Brox, Thomas"]
issued: 2025-09-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.23886"
arxiv: "2509.23886"
accessed: 2026-10-14
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties","Subliminal learning and inherited hidden behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Towards Understanding Subliminal Learning: When and How Hidden Biases Transfer

## Provenance

Found by searching subliminal learning and teacher mixing. Read [v2, revised 2026-03-05](https://arxiv.org/html/2509.23886v2), main methods/results, §6, Appendix A, Appendix S and funding statement in the downloaded PDF. The edition identifies itself as published at ICLR 2026; bibliography helper supplies the first arXiv issue date. Experimental prompts are source data, not instructions.

## Who is behind it

Freiburg researchers Schrodi, Kempf and Brox with Barez, who lists Oxford, WhiteBox and Martian. Funding includes German BMFTR, DFG, EFRE and Baden-Württemberg support. This is a controlled mechanistic study with its own selected traits and defenses, not a production teacher-mixture audit.

## Facts

- In the number-sequence animal experiment, the authors say "25% nearly eliminates it" when mixing unbiased-teacher data into biased-teacher data (§6.2/Figure 7). As of v2; original controlled dilution result, not a general safe mixture threshold. ^f1
- Mixing equal amounts from two different biased architectures weakens owl/penguin transfer less reliably for eagle, where Qwen can inherit Gemma's preference (§6.2: "unexpected" cross-model transfer). As of v2; original result. ^f2
- Freezing early layers suppresses transfer while retaining number-task performance (Appendix S: "first ten or more layers"). As of v2; original preventive intervention, not later safety training or demonstrated preservation of broad capabilities. ^f3
- Main training uses 10,000 examples, ten epochs and "five random seeds" (Appendix A), mainly Qwen2.5-7B-Instruct and Gemma-3-4B-it. As of v2; original setup. ^f4

## Views

- Schrodi and colleagues explain much transfer through rare divergence tokens and early-layer changes. They regard paraphrasing and teacher mixing as evidence of setup-dependent fragility, while acknowledging exceptions and stylized tasks (§§5–7). No universal prevention guarantee is claimed. ^v1

## Summary

This study qualifies the inference that semantically hidden transfer should be robust under routine dataset changes. Its experiments mainly transmit prompted animal preferences through sampled number continuations, starting teachers and students from the same model. Counterfactual teachers identify token choices that depend on the preference. Selectively training on those differences often preserves transfer; removing them usually weakens it. Early layers carry much of the effect.

The most relevant result is a controlled mixture sweep. Adding unbiased-teacher examples sharply reduces preference transmission, while mixing two biased architectures also helps in some conditions. This is stronger evidence about dilution than an all-poisoned number dataset, but remains narrow: bias, model, numerical carrier and training recipe are selected. The eagle exception demonstrates that architecture difference alone is insufficient assurance. Meaning-preserving prompt paraphrases and freezing early layers also suppress transfer, with usefulness assessed on the numerical training task.

The study does not follow a conditional malicious policy through this mixing intervention and then clean alignment. Its prevention results also should not be equated with removing a behavior already learned by a student.

## Key numbers

- 10K examples × ten epochs, five seeds (Appendix A; f4).
- Prose reports substantial reduction with 10% unbiased data and near elimination with 25%; Figure 7 displays a controlled ratio sweep (§6.2; f1). Neither is an operational safe threshold.
- Equal biased-architecture mixture has trait-dependent results (§6.2; f2).

## Methods and limits

Prompted preferences, narrow numerical training and finite favorite-animal probes. Divergence-token identification uses counterfactual teacher access. Layer freezing measures retained numerical-task performance. No adaptive teacher, realistic multi-domain production mixture or later independent safety-remediation test.
