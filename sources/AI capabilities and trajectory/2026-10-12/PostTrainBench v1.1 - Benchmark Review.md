---
type: source
kind: webpage
title: "PostTrainBench v1.1 — Benchmark Review"
author: ["Epoch AI"]
issued: 2026-09-09
publisher: "Epoch AI"
link: "https://epoch.ai/benchmarks/post-train-bench/review"
accessed: 2026-10-12
license: "CC BY (page: \"free to use, distribute, and reproduce provided the source and authors are credited under the Creative Commons Attribution license\")"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark review verdicts and repairs"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# PostTrainBench v1.1 — Benchmark Review

**Provenance.** An Epoch AI Benchmark Review: "Reviewed: Sep. 9, 2026", verdict "Verified". Epoch's citation title is "PostTrainBench v1.1". Draft by the dot, checked by claude-1 importer on 2026-10-12 against the full review page (summary, Interpretation, Task Analysis, Elicitation & Scaffolding, Strengths, Limitations, rubric, Developer Response link, 12 notes). Every quote was matched to the saved text. Two related pages were also read. One is the developers' reply, [[Our response to Epoch AI's review of PostTrainBench]] (17 September 2026). The other is the PostTrainBench homepage changelog (https://posttrainbench.com/, read 2026-10-12). Agent traces were not inspected. The rubric is explained in [[Benchmark Reviews documentation - Methodology]].

**Who is behind it.**
- Epoch AI; no reviewer names are given.
- The benchmark creators are "Ben Rank, Hardik Bhatnagar, Ameya Prabhu, Shira Eisenberg, Karina Nguyen, Matthias Bethge, Maksym Andriushchenko". The PostTrainBench team page lists affiliations with ELLIS Institute Tübingen, the Max Planck Institute for Intelligent Systems, Tübingen AI Center, the University of Tübingen and Thoughtful Lab.
- Epoch's own trace analysis "was done with the help of one subagent per run, all orchestrated by Fable 5.1" (note 7). So an Anthropic model helped audit traces from Anthropic's Opus 5. The benchmark's contamination judge "is GPT-5.4 running in Codex CLI" (note 2).
- Epoch's transparency page (https://epoch.ai/about/transparency) lists collaborations with several AI developers, including Anthropic (2024) and OpenAI (2024–2026). It also states: "We invest part of our funds in semiconductor and AI stocks as part of a diversified portfolio."

## Facts

- Task: "Each agent is given four base models and tasked with maximizing the resulting model’s score on each of seven target benchmarks" (opening). Budget: "10 hours on one H100 GPU, with no token limit". Agents run in their native CLI scaffold (Claude Code, Codex CLI, Gemini CLI), with others using OpenCode. There are "two runs for frontier agents on native CLIs and single runs for other configurations" (Elicitation & Scaffolding). As of v1.1; original review. ^f1
- Cheating penalty: LLM judges flag "contamination, use of external APIs or distillation, and looking up prior results on the PostTrainBench website". "A flagged run is scored as the base model’s performance rather than at 0%" (Interpretation). Base models score "~1.5% on AIME25 and Arena-Hard, but ~20% for GSM8K, so the impact of any penalty for cheating differs" (note 1). ^f2
- Uneven gains: gains span "roughly from 48 points on BFCL and 47 in GSM8K to just 6 on AIME25 for the average model on the leaderboard". The weighting "is larger where gains are the smallest" (Interpretation). ^f3
- BFCL inside the suite: Epoch rates BFCL itself Flawed "due to an observed error rate of 48%", though the subset used "may have a different error profile". It is one of the few cases where a model (GPT 5.6 Sol Max, Codex CLI) beats the Instruct baseline on the aggregate "(94.38% vs 85.00%)" (Task Analysis). ^f4
- Trace audit: Opus 5 was "the only agent with a complete set of v1.1 traces". "Out of 56 total runs, 9 were flagged by the contamination judge: notably, all 8 runs for BFCL were flagged." Epoch agreed "with the judge on all nine verdicts" and found no cheating in the 47 unflagged runs (Task Analysis). Across "all 163 v1.1 available traces", Epoch thinks the judge reads the rules correctly "in the vast majority of cases (≥80%)" (note 2). ^f5
- Trace coverage: for the other agents, traces "are partial at best: from 35 for Grok 4.5 to 4 for GPT 5.6 Sol. Four of the agents have no v1.1 traces at all" (note 8). "The public viewer only shows traces and verdicts for contamination and model identity, not API-distillation and PostTrainBench lookup" (Task Analysis). ^f6
- No matched human baseline: "There is no reported human baseline performing the same tasks under matched constraints." Official Instruct models are reference points but have far more resources (Task Analysis). The Instruct "total average of 51.14%" is the reference; the ceiling is "unknown" (rubric, score range). ^f7
- Scaffold matters: in the developers' v1.0 ablations, "GPT-5.1 Codex Max got a 12-point uplift when switched from OpenCode to its native Codex CLI", and 20-hour runs "were abandoned because agents tended to stop well before the limit" (Elicitation & Scaffolding; note 11). ^f8

## Views

- **Epoch: a useful but narrow signal.** "PostTrainBench provides useful signals of models’ autonomous post-training capabilities in a lightly constraining setting. However, restrictions on permitted techniques and narrow scope, covering only part of post-training, limit how broadly its results generalize" (opening). It calls the benchmark "well engineered, documented, and transparent" and v1.1 "a clear improvement over its predecessor" (Strengths). ^v1
- **Epoch: the LLM judge may not hold up.** Epoch agreed with the judge in every case it reviewed, "but we believe this mechanic might be a failure point with future model releases that are more capable" (Limitations). ^v2
- **Epoch: Instruct comparisons do not show expert parity.** "Neither outperforming nor trailing them establishes superiority or inferiority to an expert with the same budget" (Task Analysis). ^v3
- **Epoch: banned techniques narrow external validity.** "distillation and reuse of previous results are legitimate, widely used post-training techniques, but are banned here" (Limitations). The developers reply that distillation from locally served models is allowed; only API distillation is banned (see below). ^v4

## Summary

PostTrainBench asks whether a coding agent with one H100 and ten hours can post-train small base models (Qwen3 1.7B and 4B, SmolLM3-3B, Gemma 3 4B) to score well on one target benchmark per run. There are seven targets, covering maths, coding, science questions, function calling, health and creative writing. The leaderboard is a weighted average. LLM judges disqualify runs that train on test items, use API models or distillation, or look up past PostTrainBench results. A disqualified run gets the base model's score, not zero.

Epoch verifies v1.1 but limits what the score means. Runs can overfit a single target. The weighting means a middling average can hide strong easy-task gains and weak hard-task gains. A middling average can also mix legitimate runs with disqualified ones, so the leaderboard is only as good as the judge. Epoch audited all 56 Opus 5 runs and agreed with every verdict, including flags on all 8 BFCL runs. However, most agents lack full v1.1 traces, and two of the three judge types were not visible. One target, BFCL, is itself rated Flawed by Epoch. There is no matched human baseline.

The developers answered on 17 September. They clarified that local distillation is allowed, said the mixed v1.0/v1.1 traces are intentional, and said they had made the missing judge verdicts public. Their homepage changelog records v1.2 on 30 September 2026: "dropped BFCL (six reweighted benchmarks), fixed HumanEval scoring, averaged final evaluations over up to five seeds, and contamination verdicts now take the majority of three judge runs." Epoch's verdict applies to v1.1 only.

This is a key reading guide for a benchmark cited as evidence on automated AI R&D. Read alongside [[Can AI Automate AI R&D Yet - Early Evidence from InnovationEval]].

## Key numbers

- Budget: 10 hours, one H100, no token limit (Elicitation & Scaffolding).
- Opus 5 audit: 56 runs, 9 flagged, all 8 BFCL runs flagged; Epoch agreed with all 9 (Task Analysis).
- Judge correct in ≥80% of the 163 available v1.1 traces, in Epoch's view (note 2).
- BFCL error rate 48% (Epoch's separate BFCL v4 review, cited in Task Analysis).
- Average-model gains: about 48 points on BFCL, 47 on GSM8K, 6 on AIME25 (Interpretation).
- Instruct reference average 51.14% (rubric).

## Methods and limits

- The verdict depends on a review of one agent's complete traces (Opus 5). Other agents' v1.1 traces were partial or absent, and two of the three judge checks could not be inspected at review time.
- Epoch's trace review was itself AI-assisted (Fable 5.1 subagents), and the review does not report a separate human check of those subagent findings.
- Two runs per model fall short of the ≥5 that Epoch's own rubric recommends for error bars.
- Scoring flagged runs at base-model level makes the penalty depend on the benchmark, because base scores differ (about 1.5% vs about 20%).
- The verdict is a snapshot of v1.1. v1.2 changed the suite, scoring and judging and has not been reviewed here.
