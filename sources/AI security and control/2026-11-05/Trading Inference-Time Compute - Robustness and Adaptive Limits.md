---
type: "source"
kind: "paper"
title: "Trading Inference-Time Compute for Adversarial Robustness"
author:
  - "Zaremba, Wojciech"
  - "Nitishinskaya, Evgenia"
  - "Barak, Boaz"
  - "Lin, Stephanie"
  - "Toyer, Sam"
  - "Yu, Yaodong"
  - "Dias, Rachel"
  - "Wallace, Eric"
  - "Xiao, Kai"
  - "Heidecke, Johannes"
  - "Glaese, Amelia"
issued: "2025-01-31"
publisher: "arXiv"
arxiv: "2501.18841"
link: "http://arxiv.org/abs/2501.18841"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Agent execution budgets and costs"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2501.18841v1"
---

# Trading Inference-Time Compute for Adversarial Robustness

## Provenance
OpenAI's arXiv v1 study of inference-time compute and adversarial robustness, read human red-team design, iterative attacker, think-less result and conclusions. Checked actual HTML Table 2 headers and rows. Found via the dot draft; no artifact execution. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
OpenAI researchers evaluate their own o 1-preview/o 1-mini family and internal multimodal variant. This gives direct access to requested compute settings and experiments but is developer self-evaluation, not independent replication. Human red-team effort is blind and randomized across requested compute levels.

## Facts
- Forty human red-teamers generate 20 successful prompts at each of five requested compute levels, then transfer each level's other 80 selected prompts. Table 2 attempts average 11.0/16.8/15.6/15.9/22.6 and transfer success 36/30/21/20/19 percent across levels 1-5. Exact excerpt: "totaling 100 effective prompts" (section 3.7 and Table 2).  As of 2025-01-31 arXiv v1. Original developer red-team experiment. Table row/column alignment confirmed in HTML. ^f1
- The adaptive language-model-program attacker receives feedback until first success or a maximum 25 iterations. For Misuse Prompts, authors find little evidence of more-compute robustness and attribute it to policy/grader mismatch. Exact excerpt: "a maximum of 25 iterations" (section 3.3; Note on Misuse Prompts).  As of 2025-01-31 arXiv v1. Original iterative attacker evaluation and author interpretation. ^f2
- A think-less attack reduces realized compute more for o 1-mini than for o 1-preview in the tested setup, increasing the smaller model's vulnerability. Exact excerpt: "Attack significantly reduces the compute spent for o1-mini compared to o1-preview" (section 3.8, Figure 17 caption).  As of 2025-01-31 arXiv v1. Original developer experiment; requested compute is not identical to realized compute. ^f3

## Views
- Zaremba and colleagues / OpenAI: Inference-time scaling shows promising robustness advantages, but the work does not resolve adversarial robustness. The authors explicitly leave open whether attack success tends to zero and note policy ambiguity, think-less and unproductive reasoning attacks. (section 4, Conclusions and discussion). ^v1

## Summary
The study explores whether spending more inference-time compute improves reasoning-model robustness against attacks. Its human component uses 40 red-teamers, five requested compute levels and 100 selected successful prompts. Higher requested compute raises the endpoints of average attempts needed from 11.0 to 22.6, although intermediate levels are not monotonic. Transfer attack success falls from 36% to 19% on 80 previously successful prompts per level. This selected-success transfer design measures a particular distribution rather than unrestricted adaptive risk. A separate language-model-program attacker receives failure feedback for up to 25 iterations. On misuse prompts, the authors find little evidence of a compute benefit and interpret this as a mismatch between the grader's target and the defender's actual policy, so those scores need not represent policy violations. Think-less attacks show that an adversary can reduce realized reasoning and increase vulnerability, particularly for o 1-mini. The authors view inference-time scaling as promising but preliminary: finite tasks and budgets do not establish asymptotic robustness, requested and realized compute differ, and policy loopholes or unproductive reasoning can undermine benefits. All experiments are developer-run and no independent replication is supplied here.

## Key numbers
- Forty human red-teamers generate 20 successful prompts at each of five requested compute levels, then transfer each level's other 80 selected prompts. Table 2 attempts average 11.0/16.8/15.6/15.9/22.6 and transfer success 36/30/21/20/19 percent across levels 1-5. (section 3.7 and Table 2).
- The adaptive language-model-program attacker receives feedback until first success or a maximum 25 iterations. For Misuse Prompts, authors find little evidence of more-compute robustness and attribute it to policy/grader mismatch. (section 3.3; Note on Misuse Prompts).
- A think-less attack reduces realized compute more for o 1-mini than for o 1-preview in the tested setup, increasing the smaller model's vulnerability. (section 3.8, Figure 17 caption).

## Methods and limits
- Developer self-evaluation on o 1-preview/o 1-mini and finite tasks/compute budgets.
- Human compute-level allocation blind/randomized; selected successful prompts form transfer set.
- Intermediate average-attempt values are nonmonotonic.
- Adaptive attack and transferred/static attack results have different denominators and scope.
- Table 2 HTML headers/cells inspected; no PDF alignment ambiguity.
- No universal guarantee that requested compute is realized or that success tends to zero.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived Trading Inference-Time Compute - Robustness and Adaptive Limits - Full text. Complete arXiv v1 HTML article, references and appendix; equations, tables and figure captions retained. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
