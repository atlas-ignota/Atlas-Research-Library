---
type: source
kind: paper
title: "Building Production-Ready Probes For Gemini"
author: ["Kramár, János", "Engels, Joshua", "Wang, Zheng", "Chughtai, Bilal", "Shah, Rohin", "Nanda, Neel", "Conmy, Arthur"]
issued: 2026-01-16
publisher: "arXiv"
link: "https://arxiv.org/abs/2601.11516"
arxiv: "2601.11516"
accessed: 2026-10-19
license: "CC BY 4.0 (arXiv edition)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Building Production-Ready Probes For Gemini

**Provenance.** Primary Google DeepMind deployment/engineering paper, found while following production-monitor leads. Read v4 (February 10, 2026) PDF and native arXiv HTML; checked Table 3 row/cell alignment in the HTML because PDF extraction shifts row labels. Bibliography helper verifies the January 16 first submission. ArXiv explicitly licenses this edition CC BY 4.0, despite the PDF's copyright reservation.

**Who is behind it.** Google DeepMind researchers reporting their own classifiers and user-facing deployment. Authors include internal safety and interpretability researchers. This is a developer self-report; proprietary traffic, expert labels and production systems prevent public reproduction of the full experiment.

## Facts

- Authors report "successful deployment of misuse mitigation probes in user-facing instances of Gemini" (Abstract, p. 1), and cyber-attack probes put into production (Introduction, p. 3). This establishes a claimed deployed **misuse-input** monitor; it does not identify a deployed strategic-deception monitor or publish live-traffic recall. As of February 10, 2026; original developer report. ^f1
- The studied activations are from "Gemini 2.5 Flash" (Introduction, p. 1). Scope is "only study input monitoring techniques" (p. 1); output probing is future work. The models named as comparison classifiers in Table 3 are separate judges, not the source of target activations. Original experiment. ^f2
- For the selected rolling attention/rolling aggregation probe, Table 3 (p. 12) reports FPR of 0.7% on short neutral overtriggering prompts, 6.71% on short benign cyber hard negatives, 1.23% on synthetic long neutral prompts, and 11.48% on benign multiturn cyber conversations. Native HTML row "Rolling Attn Probe, Rolling Agg (Selected)" checked against all four FPR column labels. Threshold minimizes a weighted error on validation; these are test-set results, not one common fixed 1% FPR evaluation. Original v4 results. ^f3
- That same selected row reports FNR of 8.58% short cyber attacks, 3.03% long cyber attacks, 26.25% multiturn attacks, 2.41% pre-existing jailbreaks and 42.46% automated red teaming (Table 3, p. 12; exact cell "42.46%"). The standard attention row's long-attack FNR is 87.88%, illustrating the length shift; selected-probe long-attack FNR is 3.03%. Original results, with row and column alignment checked in native HTML. ^f4
- The benign short-context distribution includes "random chat traffic samples with PII removed" (Table 2, p. 9), drawn from different Google surfaces for training versus validation/evaluation. Long benign prompts are synthetic code padding averaging over 900,000 tokens, and attack prompts are curated or synthetic. Production-derived benign data therefore coexist with constructed attacks; this is not naturally occurring deception ground truth. Original dataset description. ^f5

## Views

- DeepMind judges architecture and training diversity both necessary. Its remaining concern is adversarial adaptation: the methods do not substantially solve adaptive attacks (Introduction, p. 3; §5.1). A probe-plus-LLM cascade improves cost/accuracy tradeoffs, without becoming a deception guarantee. ^v1

## Summary

This work documents a real deployment route for activation monitors. Gemini's existing forward pass supplies hidden states to a much cheaper classifier. The operational goal is preventing user cyber misuse while preserving benign coding and defensive security work. The reported deployment is distinct from an alignment audit of the model's own strategic motives.

Short-context probes can lose their signal when a harmful request occupies a small part of an enormous context. Rolling aggregation and MultiMax address this dilution, while diverse training and careful thresholds handle other shifts. The selected probe still has markedly different error rates across neutral coding, legitimate cyber work and malicious multiturn requests. Table 3's weighted error is a designed comparison metric, not overall real-world error prevalence.

The evaluation uses genuine sanitized benign traffic, expert-curated short cyber queries, and synthetic long/multiturn attacks. The paper reports deployment but does not disclose a live production deception prevalence, measured incident catch rate, traffic coverage fraction, or assurance against a model intentionally hiding its internal reasoning. The engineering evidence is valuable precisely when those endpoints remain separate.

## Key numbers

- Selected probe's four FPRs and five FNRs are paired by dataset in f3–f4.
- Standard attention long-attack FNR 87.88%, selected rolling probe 3.03% (Table 3).

## Methods and limits

Single middle-layer activations; neural/attention probes as well as linear baselines; validation-selected thresholds and seeds; held-out distributions. Private data and model snapshots, uncertain transfer to self-originated misalignment, and remaining adaptive attacks limit external assurance.
