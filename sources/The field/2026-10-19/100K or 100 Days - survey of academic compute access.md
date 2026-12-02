---
type: "source"
kind: "paper"
title: "$100K or 100 Days: Trade-offs when Pre-Training with Academic Resources"
author: ["Khandelwal, Apoorv","Yun, Tian","Nayak, Nihal V.","Merullo, Jack","Bach, Stephen H.","Sun, Chen","Pavlick, Ellie"]
issued: "2024-10-30"
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.23261"
arxiv: "2410.23261"
accessed: "2026-10-19"
tier: 2
areas: ["The field"]
topics: ["Public research compute access and constraints"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# $100K or 100 Days: Trade-offs when Pre-Training with Academic Resources

**Provenance.** Read the survey and opening empirical claims in arXiv v2, dated September 25, 2025 and marked COLM 2025, plus limitations and disclosures. Found through citation tracing on compute constraints. The bibliography dates initial submission October 30, 2024; use the v2 figures below. Survey Appendix A and training tables were not comprehensively audited.

**Who is behind it.** Brown University computer-science researchers, using Brown computing resources; partial support from a Brown Presidential Fellowship for Khandelwal. Stephen Bach discloses an advisory relationship with Snorkel AI. Their motivation is to make academic pretraining more feasible; respondents were recruited through the authors' academic/social channels.

## Facts

- April 2024 recruitment over three weeks produced "50 researchers across 35 international institutions"; approximately 60% were PhD students (§2, p. 2). Original convenience survey via word of mouth, Twitter and inter-university Slack. It is not a representative safety-research or nonprofit sample. ^f1
- "85%" reported zero cloud-compute budget (§2, p. 2). Resources were measured per individual or per project, rather than as a whole-lab GPU inventory. Original April 2024 self-report; no annual dollar shortfall is inferred. ^f2
- "66% of respondents rated their satisfaction" at three or below on a five-point scale, and "41%" reported no multi-node support (§2, p. 3). Original survey responses; the text interprets low satisfaction as some desired experiments being too expensive. Per-question valid-response counts are not given in this passage. ^f3
- The study spent approximately "2,000 GPU–hours" benchmarking nearly 3,000 configurations (§1, p. 2). Original experiment accounting for the authors' benchmarking effort, not survey respondents' access and not all complete pretraining runs in the tables. ^f4

## Views

- The authors argue that clearer feasibility information and training optimizations can expand academic experimentation despite small hardware budgets. Their example is replicating Pythia-1B on four A100s in 18 days (§1, p. 2); training times are benchmark-derived estimates, not proof of an independently rerun complete original training trajectory. ^v1

## Summary

The survey adds practical detail that broad spending totals miss: how many accelerators an individual can use, which kind, for how long and with what inter-node connectivity. Its respondents mostly lacked cloud budgets and relied on university hardware. Satisfaction and multi-node responses support a constraint on the range of experiments some academics consider feasible, without quantifying a safety-specific funding need.

The paper then benchmarks models and training configurations to improve that feasibility assessment. It finds that optimization and current hardware can make some earlier models substantially cheaper in GPU-days than their original reported runs. That is a mechanism for reducing compute constraints, alongside obtaining grants. It does not establish that academic labs can test frontier-scale claims on the same resources: its model range and hardware setting are much narrower.

This is a small, self-selected international academic sample, and the paper was revised after its original preprint. The headline title compares purchasing hardware and waiting for training; it should not be reported as a cash grant size or a universal cost of safety research.

## Key numbers

50 researchers, 35 institutions, April 2024; 85% zero cloud budget; 66% satisfaction at most 3/5; 41% no multi-node support; approximately 2,000 GPU-hours of author benchmarking (f1–f4).

## Methods and limits

Convenience recruitment, self-report and hardware-specific benchmarking. Detailed table values were not reused. GPU-hours, GPU-days, purchase costs and wall-clock time are different measures; no present-day price recommendation is made.
