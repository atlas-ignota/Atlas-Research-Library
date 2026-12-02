---
type: source
kind: paper
title: "Would this change your answer? Evaluating Explanations of LLM Behavior In The Wild with Counterfactual Experiments"
author: ["Karvonen, Adam", "Ong, Euan", "Kantamneni, Subhash", "Marks, Samuel"]
issued: 2026-08-17
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.16747"
arxiv: "2608.16747"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Would this change your answer? Evaluating Explanations of LLM Behavior In The Wild with Counterfactual Experiments

**Provenance.** Primary Anthropic/Fellows paper, read v1 methods, main interpretability comparison, robustness and discussion with a parallel reader. [Anthropic's CHIVE post](https://alignment.anthropic.com/2026/chive/) is another presentation of the same work. Bibliography helper verified the arXiv record and returned `retracted: false`.

**Who is behind it.** Karvonen (Anthropic Fellows) and three Anthropic researchers evaluate tools of a kind their organization uses in audits. The negative result is useful counterevidence to treating plausible readouts as automatically useful causal explanations.

## Facts

- CHIVE measures the target's behavior using "30 responses per prompt" and mostly WildChat prompts, augmented by about 9% agentic transcripts (§2, p. 3). Counterfactual input edits supply empirical behavioral labels. Original August 2026 pipeline; in-the-wild prompt provenance does not make all investigated behavior deception. ^f1
- Main interpretability targets are Qwen3-8B and Gemma-3-27B-IT; Claude Opus 4.8 predicts whether an edit changes behavior, with up to five read-only calls to an activation oracle, NLA or SAE (§3, pp. 5–6). "none of the three tool predictors improves on the transcript-only baseline" (§3.2, p. 6). Original comparison; no deception TPR/FPR measurement. ^f2
- The negative result also holds using GPT-5.5 or Gemini-3.1-Pro predictors and across tool-call/token-budget sweeps (Appendix C). On the reported Gemma sweep, paired AUC uplift ranges −.012 to +.004, with each 95% bootstrap interval spanning zero (Appendix C.2). Original robustness analysis; source comparisons concern counterfactual prediction, not monitor accuracy on hidden objectives. ^f3

## Views

- The authors argue that some successes on narrowly fine-tuned model organisms may exploit anomalous concepts that are easier to detect than ordinary behavioral causes (§5). They caution that counterfactual prediction is itself a proxy for harder audit claims; they do not conclude that all interpretability interventions fail. ^v1

## Summary

CHIVE investigates surprising model behavior by changing the input and resampling the outcome. This creates an empirical test of an explanation: can it predict which changes matter? The paper compares transcript-only prediction with access to popular activation explanation tools on naturally occurring behavior distributions.

The tool interfaces yield no uplift on the main targets or robustness checks. This challenges the assumption that readable internal-state descriptions necessarily improve causal diagnosis. It does not directly measure lying, and it cannot establish a false-positive or false-negative rate for a deception monitor.

The study intentionally limits tools to observation. Allowing interventions on activations or prompts could approximate the ground-truth experiment rather than predict it. Consequently, steering and activation patching fall outside the result. The distinction is relevant when assessing developer claims: actual audit use is evidence of a workflow, while independently measured usefulness for specific inference tasks is another question.

## Key numbers

- 30 target responses per prompt; approximately 9% agentic prompt augmentation (f1).
- Three tool families; no main uplift on two targets; robustness sweep −.012 to +.004 AUC uplift (f2–f3).

## Methods and limits

Model-assisted discovery and prediction; natural prompts with selected surprising behaviors; counterfactual edits; observational tool access only. This is explanation validation rather than a direct deception-monitor benchmark or deployed-traffic study.
