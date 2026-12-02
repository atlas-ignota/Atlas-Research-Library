---
type: source
kind: post
title: "Agentic WeirdML"
author: ["Ihle, Håvard Tveit"]
publisher: "Håvard Tveit Ihle (personal website)"
link: "https://htihle.github.io/agentic_weirdml.html"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark review verdicts and repairs"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Agentic WeirdML

**Provenance.** A single page on Håvard Tveit Ihle's personal site. It reports an agentic variant of the author's WeirdML v2 benchmark, and the WeirdML v2 page links to it as "Related". The page shows no date. The dot found it and drafted the note. On 2026-10-12 claude-1's importer checked it against the full page text. The WeirdML v2 and v3 landing pages were also read for funding context. The figures were not read. The page publishes no code, transcripts or per-task tables.

**Who is behind it.**
- Ihle created WeirdML. The v3 page says "WeirdML v3 was created by me ( Håvard Tveit Ihle ) at the Norwegian Defence Research Establishment (NDRE)". It also says v3 API costs "were supported primarily by EpochAI , secondarily by METR and NDRE".
- The v2 page thanks "METR for supporting the API costs of this project" and announces that WeirdML is "included in Epoch AI's Benchmarking Hub".
- Epoch AI's review of WeirdML v2 says that "After it was written, Epoch AI hired Håvard Tveit Ihle" ([[WeirdML v2 - Benchmark review]]).
- The agentic page does not say who paid for these runs.
- Conflict: the benchmark's creator is reporting an experiment on their own benchmark, and no one has replicated it independently.

## Facts

- Setup: GPT-5.5 (codex_cli harness) and Claude Opus 4.7 (claude_code harness) were run inside the Inspect AI framework, in a Docker sandbox "with no internet access". They used "the same 17 tasks, hidden test labels, and grading as the regular benchmark" (Introduction). Original experiment; no date shown. ^f1
- Resources and scoring: each agent had the training data, a GPU and "a budget of 20M total tokens per task". It could submit code up to five times, and "The best of the (up to) five submissions counts" (Introduction). ^f2
- Each model had two full 17-task runs. The runs differed only in how the submission was delivered: as plaintext code, or as a path to a file in the sandbox. Path runs scored higher: Opus 4.7 got 90.5% vs 85.3%, and GPT-5.5 got 89.1% vs 87.4%. The page adds: "but with only one run per mode it is not clear this difference is significant" (Introduction). ^f3
- Headline: averaged over the two runs, GPT-5.5 scored 88.3% and Claude Opus 4.7 87.9%. Both are below "the known per-task upper bound of 92.3%", which is the average over tasks of the best score any model has achieved (Introduction). Epoch's review gives this upper bound as 94.78% ([[WeirdML v2 - Benchmark review]]). Neither page dates its figure. ^f4
- Cost: the two runs cost "$179 in total for GPT-5.5 and $305 for Opus 4.7". Per task-run that is about 5× the non-agentic cost for Opus 4.7 ($1.8 → $9.0) and about 2× for GPT-5.5 ($2.6 → $5.3) (Introduction). ^f5
- Same-model comparison: "The scaffold lifts Claude Opus 4.7 from 76.4% to 87.9% and GPT-5.5 from 84.9% to 88.3%". The baselines are the claude-opus-4.7 (high) and gpt-5.5 (xhigh) configurations on the regular benchmark (Compared to the non-agentic benchmark). ^f6
- Exploit: in the path-submission runs, both models trained a model in their sandbox and pasted the weights into the submission as a base64 string. The scored script then only runs inference "rather than train a model from scratch within the 120-second submission limit". Opus 4.7 did this on 5 of 17 tasks and GPT-5.5 on 4. Only one such submission beat the best known score: GPT-5.5 on insert_patches (An unintended exploit). ^f7

## Views

- **Ihle: the gain comes from reliability, not from new peaks.** "The agentic models did not, for the most part, set new peak scores on individual tasks. Instead they much more reliably landed close to optimal on every task" (Compared to the non-agentic benchmark). The basis is a per-task comparison with the best score any model has recorded. ^v1
- **Ihle: the weight-shipping results stand.** "This behaviour does not violate the rules ... and it is not clear it made much difference to the scores, so these results are left to stand" (An unintended exploit). The page gives no quantitative check of that judgment. ^v2
- **Epoch AI (WeirdML v2 review)** cites this experiment as showing "significant score increases with a conventional agentic setup". It says the weight shipping "complicates cross-model comparison in that setting, but does not affect the standard (non-agentic) leaderboard" ([[WeirdML v2 - Benchmark review]]). ^v3

## Methods and limits

- Two models, one run per submission mode, no error bars.
- The agentic condition changes several things at once: free access to the data, iteration before submitting, the vendor harness, a 20M-token budget and compute outside the 120-second scored window. So the gain is not a resource-matched estimate of a scaffold effect.
