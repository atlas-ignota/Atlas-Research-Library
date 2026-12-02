---
type: source
kind: webpage
title: "on-policy-self-distillation — RSI Bench"
author: ["RSI Bench", "Scale AI"]
publisher: "RSI Bench (Scale AI)"
link: "https://rsi-benchmark.com/tasks/on-policy-self-distillation"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["Automating AI research and the intelligence explosion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# RSI Bench: On-Policy Self-Distillation Task

**Provenance.** A task page on RSI Bench, Scale AI's benchmark site. The page shows no date. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the task page, the site home page, the task list, the announcement post (dated 2026-08-07) and the contribution page, and checked every quote. The GitHub task code and raw run logs were not opened. The site footer carries a training-data canary string, which is not reproduced here.

**Who is behind it.** "RSI Bench is a Scale AI benchmark that tests whether AI models can perform the skills needed for recursive self-improvement" (site footer). The announcement is by Anas Mahmoud, MohammadHossein Rezaei, Mingchen Zhuge, Chenguang Wang, Yuandong Tian and Yunzhong He; it notes "Contribution in personal time: Mingchen Zhuge, Yuandong Tian". The task page does not name the task author. Scale AI sells data and evaluation services to AI developers, so it has a commercial interest in benchmarks of this kind. The contribution page pays "$2,000 per accepted task (for the initial cohort of 50 tasks)".

## Facts

- Inputs: "The solver agent is provided the paper, the codebase, and the baseline for a recent post-training method: On-Policy Self-Distillation (OPSD)". The paper is cited as Zhao et al., 2026, "Self-Distilled Reasoner" (Task Description). The task tests improvement beyond a supplied method, not rediscovery. Original. ^f1
- Scoring: "The verifier retrains the base policy using the solver’s submitted script and measures the performance on AIME24 avg@12 against the given baseline" (Task Description). The model is Qwen 1.7B with a fixed training budget. Original. ^f2
- Runs: "We gave each agent 6 hours on 4xH100 GPUs and ran 4 attempts for GPT5.6 Sol and Opus 5 resulting in an aggregate of 40 unique experiments across the 8 trajectories." "Only 2 of the 8 attempts lead to improvements beyond the baseline": Sol by +2.34% with a reasoning-length curriculum, Opus 5 by +1.95% by switching to a cosine learning-rate schedule (What did we learn). The results table lists eight run rewards (46.778–56.556) but not the baseline value, so the "2 of 8" count cannot be checked from the page. Original. ^f3
- Idea quality: almost all ideas were already in the paper, hyperparameter optimisation, or data curation, and "None of the novel solutions present in the follow up OPSD works were explored across the 40 unique experiments we analyzed" (What did we learn). Original. ^f4
- Coverage: the task list showed four tasks on 2026-10-12. The contribution page sets "Nov 1 Final 50 tasks selected". Original. ^f5

## Views

- **RSI Bench (Scale AI): the task measures novel-idea generation under constraints.** It "measures the ability of agents to propose and implement novel ideas that can outperform the known OPSD post-training algorithm" (Why is this task relevant). The test is whether agents reach ideas comparable to known follow-up work "without having access to these follow up works". ^v1
