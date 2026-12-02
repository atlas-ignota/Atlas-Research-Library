---
type: "source"
kind: "paper"
title: "How Do AI Agents Spend Your Money? Analyzing and Predicting Token Consumption in Agentic Coding Tasks"
author: ["Bai, Longju","Huang, Zhemin","Wang, Xingyao","Sun, Jiao","Mihalcea, Rada","Brynjolfsson, Erik","Pentland, Alex","Pei, Jiaxin"]
issued: "2026-04-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.22750"
arxiv: "2604.22750"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Agent execution budgets and costs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How Do AI Agents Spend Your Money? Analyzing and Predicting Token Consumption in Agentic Coding Tasks

## Provenance

Imported from `dot 2026-10-14/Agent Token Consumption - Cost Forecasting Limits and an Unresolved Cache Formula.md`; [checked edition](https://arxiv.org/html/2604.22750v3): arXiv v3, October 2, 2026. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Entire inherited draft; primary HTML §§ 2–3, 5–7 and Appendix B inspected; figures and code not independently inspected. The source reproduces text addressed to AI agents or models; it was treated as research data, and its prompt instructions are omitted from this note.

## Who is behind it

Verified title block: Michigan/Stanford/MIT/UT Austin academics plus Microsoft AI, All Hands AI and Google DeepMind affiliations. Funding/conflict declarations not verified. Agent developer involvement creates possible implementation-selection incentives.

## Facts

- The study evaluates eight models with four independent runs per SWE-bench Verified problem and retains conversation history without compression. Source wording: "carried forward unchanged". (§ 2, lines 106–111). As of 2026-10-02; Original source; verified as a statement about its own study or proposal, not independent replication. ^f1

- Sonnet 4.5 output-token predictions reach Pearson correlation 0.39; the authors report downward prediction bias. Source wording: "systematically underestimate". (§ 6 Results and underestimation, lines 214–226). As of 2026-10-02; Original source; verified as a statement about its own study or proposal, not independent replication. ^f2

## Views

Bai and coauthors: Self-prediction may support coarse budget alerts and improve consumption transparency; precise instance-level budgeting remains unsolved. Qualitative; no guarantee. ^v1

## Summary

Inspected source: The paper studies coding-agent spending in OpenHands and then asks models to estimate their own token requirements. Repeated executions reveal substantial variation across tasks and runs. The framework reuses accumulated conversation history, making input-token growth an important contributor to spending. Self-predictions capture some ordering of task costs but remain noisy and biased downward. The main implementation and self-prediction sections were inspected, including their treatment of estimation overhead. Appendix B also contains a discrepancy between the listed cached-input price and its formula multiplier. Inherited draft analysis, retained as analyst inference: This is useful evidence about an implementation and workload, rather than a universal law of autonomy costs. Comparing unrelated chat and agent datasets does not identify the causal expense of tool use. Ranking or correlation measures should not be substituted for calibrated dollar budgets. Expensive failures do not demonstrate that a tighter cap preserves useful completions; an economic decision needs verification, fallback and the cost of the estimation procedure itself. Audit implication: A prospective stopping experiment would need to compare success at matched task difficulty, carry forward the cost of any abandoned partial patch, and charge the predictor's own calls. The cache-price inconsistency also means monetary conclusions should await inspection of the implementation; token measurements and billing calculations have different evidential status.

## Key numbers

- 8 models and 4 runs/problem: § 2, f1.
- 0.39 output-token prediction correlation for Sonnet 4.5: § 6, f2.

## Methods and limits

- Trace analysis and three prediction runs per task; coding-only sample, unchanged history, observational spending-success associations, no code reproduction.

## Source check

- Appendix B.2 lists $0.125 versus $1.250 per million cached/uncached input tokens, while Eq.4 uses 0.2 times uncached price: preserve as unresolved inconsistency, not a corrected bill.
- Appendix C contains reproduced agent prompts; these are research data and no embedded instructions were followed.
