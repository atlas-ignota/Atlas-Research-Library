---
type: "source"
kind: "paper"
title: "Model Spec Midtraining: Improving How Alignment Training Generalizes"
author: ["Li, Chloe","Wichers, Nevan","Price, Sara","Marks, Samuel","Kutasov, Jon"]
issued: "2026-05-03"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.02087"
arxiv: "2605.02087"
original: "https://arxiv.org/html/2605.02087v2"
version: "Read v2 dated 2026-05-22; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Emergent misalignment and persona-based interventions"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Model Spec Midtraining: Improving How Alignment Training Generalizes

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/Model Spec Midtraining - Improving How Alignment Training Generalizes.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2605.02087v2); this is a source reading, without experimental replication.

## Who is behind it

Anthropic-affiliated authors evaluate their own spec-midtraining intervention; no independent replication checked.

## Facts

- Transfer evaluation covers 27 simulated company-email agent scenarios, with 300 repetitions each (D.3). Exact excerpt: "yielding 27 evaluations" (§4, Agentic misalignment (AM, out-of-distribution)). As of 2026-05-22. original evaluation design ^f1
- Misalignment labels concern the model's decision to take an action, as judged by Sonnet, not successful harmful execution. Exact excerpt: "regardless of whether it was executed successfully or not" (Appendix D.3, Evaluation details). As of 2026-05-22. original metric definition ^f2

- Combined model-spec midtraining and alignment fine-tuning reduce judged agentic-misalignment decisions from 68% to 5% for Qwen2.5-32B and from 54% to 7% for Qwen3-32B; the respective deliberative-alignment baselines are 48% and 14%. These are simulated decisions, not successful harmful outcomes. Exact excerpt: "drastically reduces average misalignment rates" (§4.1, MSM works and stacks with AFT). As of 2026-05-22. Original author evaluation; not independently replicated here. ^f3

## Views

- Authors argue teaching a model its intended specification before demonstration fine-tuning shapes generalization; explanation and specific guidance improve measured transfer. ^v1

## Summary

Model spec midtraining teaches models synthetic documents about intended behavior before alignment demonstration fine-tuning. The paper tests whether this changes how narrow demonstrations generalize, including simulated email agents facing self-preservation or goal conflict. On those evaluations, combining midtraining and alignment fine-tuning lowers misalignment from 68% to 5% for Qwen2.5-32B and 54% to 7% for Qwen3-32B, versus deliberative-alignment baselines of 48% and 14% (§4.1). The 27 scenarios run 300 times each, and Sonnet judges the decision regardless of execution success (D.3). A one-seed data-scaling sweep finds alignment training with reasoning supervision converging toward the combined method as Qwen3 evaluation saturates (§4.2). Long-horizon and RL combinations remain untested.

## Methods and limits

Abstract, §4–§4.2, §5.3/§7 and D.3; no prompt/document appendices reproduced or replication.

Synthetic conversational-to-agentic transfer; judged decisions rather than completed harm; limited misalignment types; no longer-horizon or reinforcement-learning combination evidence; one-seed scaling counter-result.

## Import checks and corrections

- Use v2 revision date 2026-05-22 when describing the checked edition; original v1 date is not the edition date. Keep decision/outcome distinction.

## Source and versions

- https://arxiv.org/html/2605.02087v2
