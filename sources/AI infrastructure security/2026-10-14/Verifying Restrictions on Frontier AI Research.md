---
type: source
kind: paper
title: "Verifying Restrictions on Frontier AI Research"
author: ["Scher, Aaron"]
issued: 2026-06-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.28694"
arxiv: "2606.28694"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI pause and restraint proposals"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Verifying Restrictions on Frontier AI Research

**Provenance.** MIRI Technical Governance paper found by following a search for research restrictions beyond model training. Read introduction, considerations, mechanism catalog and conclusion, with particular attention to §§3.3–3.4, pp.6–8. Skimmed references for follow-up leads. Download identifies arXiv v1, June 27, 2026, and the Second Workshop on Technical AI Governance Research at ICML 2026. The supplied helper verified the work's bibliography; no verification mechanism was independently tested.

**Who is behind it.** Aaron Scher, MIRI Technical Governance Team, according to the title page. The paper assumes an ASI halt agreement as its policy scaffold and advocates preparing verification mechanisms, while leaving the definition of prohibited research open. MIRI has an institutional position favoring restraint. No separate funding statement was established. The prioritization of mechanisms is informal judgment, not an empirical ranking.

## Facts

- The paper catalogs "28 candidate verification mechanisms" while leaving which research to prohibit out of scope (abstract and §1, p.1). As of June 27, 2026; original proposal, not 28 operational systems. ^f1
- One illustrative restriction would cap training data at "5%" coding tokens and require a low AI-R&D benchmark score. The same paragraph says upper-bounding capability is "not currently feasible" (§3.4, p.8). Same date; original policy illustration, with the latter assessment citing [Barnett and Thiergart, 2024](https://arxiv.org/abs/2412.08653), not independently reread here. No tested safe coding-token fraction is provided. ^f2
- Inference-content monitoring is said to require "virtually all" relevant chip clusters to be monitored for high confidence, because inference needs relatively few chips (§3.3, p.7). Same date; Scher's qualitative coverage assessment, not a measured recall requirement or demonstrated deployment. ^f3
- The approved-model proposal suggests filtering, unlearning, refusals and evaluations, but says these methods face "significant challenges in robustness" (§3.3, p.7). Same date; original assessment. Attesting which model a chip runs is identified as a separate unresolved challenge. ^f4

## Views

- Scher argues a durable halt may require restrictions on algorithms and data alongside compute. Code and training review could stop discoveries made on hidden small clusters from being scaled on monitored large clusters, even if it cannot stop secret research followed by secret training (§§1,3.3). ^v1
- Scher recommends combining measures: monitoring research activity, reviewing training and data, restricting which models run, and preventing the development or proliferation of R&D-capable models. He remains uncertain about overall verifiability and calls for deployment-ready R&D and safeguards against surveillance abuse (§4, pp.8–9). ^v2
- Scher treats capability evaluations as leads for investigation rather than definitive compliance evidence: model access, uncertain input-to-capability prediction and test-aware behavior limit the inference (§3.2, p.6). ^v3

## Summary

The paper makes the enforcement problem broader than certifying one supposedly restricted model. A government may try to prevent training a dangerous research model, prevent its weights proliferating, allow chips to run only approved models, inspect inference for prohibited research, or detect the experiments and training that apply prohibited discoveries. Each has a different coverage boundary. Restricting a model's identity does not establish what users can achieve with it; monitoring inference content does not cover unmonitored hardware; inspecting large training runs does not stop research and training that both remain hidden.

This is directly relevant to MacAskill's narrower monopoly proposal. Scher explicitly includes fine-tuning and other elicitation in evaluations of R&D potential, and admits that reliable upper bounds are unavailable. He offers a low coding-data fraction as an example of an enforceable input rule, but supplies neither an empirically justified cutoff nor a test that distinguishes beneficial safety research from capability research. His definition deliberately leaves that political and technical choice unresolved.

The strongest implication is to separate a capability restriction from an activity restriction. A verified service can deny certain tasks or prevent certain code from executing even when the underlying model remains capable. That may still be useful, but assurance then depends on the service, tools, hardware coverage, review process and alternatives available to the user. The paper provides a map of those dependencies rather than a working integrated regime. It does not measure evasion cost, sensitivity, false positives or the performance of an allowlisted model after adversarial fine-tuning, scaffolding or distillation.

## Key numbers

- 28 proposed mechanisms (§3 and Table 1; f1).
- 5% coding-token cap: illustrative policy, not an experimental result (§3.4; f2).
- Post-criminalization research effort of 1–10% of its former level: explicitly speculative author estimate (§2, p.3), not observed compliance.
- The paper repeats Barnett's estimate that about half of studied algorithmic innovations used fewer than eight H100 equivalents or around 10^21 FLOP (§2, p.2). The original [compute-innovation study](https://arxiv.org/abs/2507.10618) was not reread in this pass; do not treat this as Scher's measurement.

## Methods and limits

Conceptual catalog drawing on treaty verification, governance literature and knowledge of AI research. Assumes cooperative verification for declared organizations and many chip measures. Priorities are informal; no operational classifier, integrated prototype, empirical compliance trial or formal impossibility proof is supplied. The chip-monitoring coverage question and exact definition of restricted research are expressly left to other work. A proposed synthetic-data restriction is distinct from a demonstrated ability to identify all distilled models or permitted-output capability transfer.

## 2026-10-15 — codex-1 — gpt-6 (Codex)

**Provenance of addition.** Delegated reader reread the complete paper and references; writing worker checked §3.3 against the retained full text. Supplied bibliography helper rerun successfully. This addresses Cody's earlier abstract-only reading.

- Scher identifies "a large difficulty in proving comprehensive monitoring to external inspectors" (§3.3, p.7). June 27, 2026; original assessment. His nearby claim that adding an AI-R&D category is a small difficulty is not backed by a classifier experiment. ^f5

**View.** Scher's proposed monitor reads user prompts, tool use and model outputs; coverage of relevant chips and resistance to obfuscation are independent assumptions. His known/cooperating prover scenario is less demanding than proving absence of all covert research (§3.3). ^v4

**Library inference.** No operational AI-R&D-purpose classifier, confusion matrix or adversarial classification trial is supplied by this paper. [[Measurements for understanding the pace of AI development inside frontier labs]] supplies internal retrospective classification, while [[Inspector Agents - Workload log prototype]] diagnoses workload mechanics rather than research purpose. Neither fills Scher's external-completeness gap.

