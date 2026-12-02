---
type: "source"
kind: "paper"
title: "Act or Escalate? Evaluating Escalation Behavior in Automation with Language Models"
author: ["DiSorbo, Matthew DosSantos","Ju, Harang"]
issued: "2026-03-31"
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.08588"
arxiv: "2604.08588"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Automation transparency and manual fallback"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Act or Escalate? Evaluating Escalation Behavior in Automation with Language Models

## Provenance

Imported from `dot 2026-10-14/Act or Escalate - Supplied Accuracy Signals Are Not Self-Knowledge.md`. Two quoted fact blocks were checked against [arXiv v1 HTML, March 31, 2026; sections 2–6, limitations, LLM disclosure and signal-ablation appendix.](https://arxiv.org/html/2604.08588v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Authors’ affiliations are Harvard Business School and Johns Hopkins Carey Business School.

## Facts

- The experiment evaluates eight models over four main recorded-decision datasets, with MoralMachine as a supplementary robustness check; each condition samples "250 scenarios (50 for thinking runs)" (§3.3). As of arXiv v1, March 31, 2026; original author experiments. ^f1

- The reported "self-estimated accuracy" is recovered by mapping an unsignalled escalation rate onto the model’s signal-conditioned escalation curve (§5), rather than directly asking for confidence. As of arXiv v1, March 31, 2026; original inference procedure whose interpretation depends on the mapping assumptions. ^f2

## Views

Attributed to DiSorbo, Matthew DosSantos; Ju, Harang. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors advocate characterizing escalation before deployment: locally supported. Near-perfect performance means following a supplied-probability decision rule, not avoiding real-world errors. Fixed costs, effectively correct human escalation and recorded-preference labels limit transfer. Library inference: validate signal calibration, human error and review capacity separately; policy compliance is not end-to-end safety. ^v1

## Summary

DiSorbo and Ju study the decision to implement a language model’s prediction or escalate it to a human. The model compares an expected error cost with the cost of review, using binary tasks derived from recorded hotel bookings, loan approvals, toxicity labels, and movie preferences. Eight models from four families are evaluated, and a moral-dilemma dataset appears in supplementary analysis. Prompt conditions vary explicit accuracy signals, cost ratios, and reasoning. Most conditions contain 250 scenarios; reasoning runs contain 50.

The experiments find considerable model and domain variation in escalation profiles. Their measure of a model’s implicit confidence is indirect: the authors locate its unsignalled escalation rate on a signal-conditioned curve. This can diagnose behavior under the authors’ model, but should not be treated as a direct measurement of introspective confidence. Fine-tuning a small Qwen model on reasoning templates teaches it to extract a supplied probability and perform the expected-cost calculation, including on a held-out recommendation domain. Removing the probability signal markedly reduces agreement with the target policy even when arithmetic remains correct.

The strongest supported result concerns compliance with an explicit decision rule using supplied accuracy information. Binary recorded-preference tasks, fixed known costs, and the simplified human-review alternative constrain deployment relevance. Actual reviewer fallibility, capacity, and probability calibration need separate validation.

## Key numbers

- Eight models over four main datasets; 250 scenarios per condition, or 50 for thinking runs (§§3.1–3.3).

## Methods and limits

- Binary labels are recorded human decisions, not universal objective welfare ground truth.
- Accuracy inference assumes signal/no-signal escalation profiles have a comparable interpretation.
- Known fixed costs and simplified human escalation differ from resource-constrained deployment.

## Source check

- LLM disclosure confirms assistance drafting/editing, plots/figures and experimental code.
- Main text reports perfect supplied-signal SFT; preserve the draft’s separate Table 4 boundary-case qualification instead of universal perfection.
