---
type: "source"
kind: "report"
title: "Evidence for inference scaling in AI cyber tasks: Increased evaluation budgets reveal higher success rates"
author: ["UK AI Security Institute","Irregular"]
issued: "2026-03-05"
publisher: "UK AI Security Institute"
link: "https://www.aisi.gov.uk/blog/evidence-for-inference-scaling-in-ai-cyber-tasks-increased-evaluation-budgets-reveal-higher-success-rates"
accessed: "2026-10-13"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","AI inference cost and energy","Agent execution budgets and costs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Evidence for inference scaling in AI cyber tasks: Increased evaluation budgets reveal higher success rates

**Provenance.** Read complete short primary page. March 5 date comes from [AISI's blog listing](https://www.aisi.gov.uk/blog), checked by the parallel reader; the article itself has no visible date. Related later synthesis: [[How Inference Compute Shapes Frontier LLM Evaluation]].

**Who is behind it.** Government AISI and commercial evaluator Irregular report separate private task subsets; task-level reproduction details are incomplete.

## Facts

- AISI's 50M-token-cap evaluations had "average cost per run was around $10" and "maximum cost per run below $60" (cost discussion). Original March 2026 evaluation costs, not costs of successful attacks. ^f1
- Approximately 8% of AISI tasks were solved only after raising 10M to 50M tokens: "from 10 to 50 million tokens" (results). Same original study; selected private tasks. ^f2

## Views

- AISI recommends measuring capability over larger budgets and comparing cost per success; scaffold and model contributions remain difficult to separate (limitations/evaluation discussion). ^v1

## Summary

AISI expanded token budgets while Irregular expanded turn limits, both with context-management scaffolding. Additional inference exposed late successes that smaller evaluations missed. That creates a measurement problem for policies based on low-budget capability scores.

The quoted costs concern individual evaluation runs, including failures. They exclude the surrounding campaign, physical or organizational resources, and the cost of obtaining a capable model. They do not identify GPU requirements or certify a catastrophe. The selected sample establishes a scaling effect more convincingly than precise success probabilities.

The practical lesson is to ask whether the resources used in testing were enough to support a capability conclusion before relying on that conclusion for access controls. An inexpensive run can still consume a large token allowance; price is not an intrinsic measure of computational work. It also does not measure the probability that a defender would detect and stop the activity. Those quantities need separate evidence. A future estimate for a severe outcome should disclose the successful workload, failed attempts and environment assumptions together, so that an observed evaluation cost cannot become a supposed universal attack budget.

Performance comparisons should retain the test's success denominator, rather than comparing expenditure alone between systems completing different workloads.

## Key numbers

- 50M-token cap, ~$10 average and <$60 maximum run cost; ~8% late-solved tasks (f1–f2).

## Methods and limits

Private selected tasks; limited repeats; cyber-domain result, not a general attack-cost model.
