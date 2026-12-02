---
type: source
kind: report
title: "WeirdML v2 – Benchmark review"
author: ["Epoch AI"]
issued: 2026-08-10
publisher: "Epoch AI"
link: "https://epoch.ai/benchmarks/weirdml/review"
accessed: 2026-10-12
license: "Creative Commons Attribution (Epoch AI site notice)"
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

# WeirdML v2 – Benchmark review

**Provenance.**
- One of Epoch AI's Benchmark Reviews, marked "Reviewed: Aug. 10, 2026", with verdict "Verified".
- A footnote says "This review was written prior to 8/10/2026, with later minor edits", so the text read may differ from the August version.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full page text: Interpretation, Task Analysis, Elicitation and Scaffolding, Limitations, Additional Results, the rubric text, Developer Response and the footnotes.
- The creator's WeirdML v2 and v3 pages were also read for funding context. No hidden tasks were inspected.
- Related: [[Agentic WeirdML]] (the creator's agentic experiment).

**Who is behind it.**
- Credited to "Epoch AI"; the reviewers are unnamed. The benchmark creator is Håvard Tveit Ihle.
- Independence is limited:
  - The review discloses that "After it was written, Epoch AI hired Håvard Tveit Ihle, the benchmark creator" (footnote 1).
  - The creator's v2 page says "WeirdML is now included in Epoch AI's Benchmarking Hub".
  - The v3 page says its API costs "were supported primarily by EpochAI".
  
  So Epoch hosted the benchmark, funded its successor and then hired its creator.
- "The developer declined to respond" (Developer Response).
- By contrast, Epoch rated [[Berkeley Function Calling Leaderboard (BFCL) v4 - Benchmark review|BFCL v4]] and [[TextQuests - Benchmark review|TextQuests]] "Flawed".

## Facts

- Scope: "WeirdML v2 does a good job of measuring whether a model can write PyTorch code to solve an unfamiliar, well-specified ML problem under a fixed compute budget in a non-agentic setting" (introduction). Review, August 2026. ^f1
- Protocol: the tests run "under a 120-second, single-GPU compute ceiling, with feedback across five attempts, scored on the best attempt" (Interpretation). Each submission runs on a TITAN V GPU (12GB). The cap is down from 600 s in v1 (Elicitation and Scaffolding). ^f2
- Access: "We were able to inspect all prompts and data for all 19 of the tasks (including those that are normally kept private)". 17 tasks are scored and 13 of them are hidden (Task Analysis; introduction). The two extra tasks, Shuffle Easy/Hard, were dropped for prompt issues (footnote 2; Limitations). ^f3
- Runs: "~5 runs/model in v2 (only 2 for several expensive models)" (Elicitation and Scaffolding). The rubric names "o3-pro, Claude-4-opus, and Gpt-4.5" as having "only had 2 runs/task" (rubric, Statistical adequacy). ^f4
- Untested goals: "Understanding the data" and "Improve from feedback" are "not separately measured". On feedback: "because the final score is the best of five submissions, additional attempts can improve scores even without using feedback" (Limitations). ^f5
- Compute: "a correlation of r=0.88 between log median submission execution time and accuracy across the 17 tasks". Epoch adds: "The correlation is ambiguous" (Additional Results). The dot's draft wrongly said this was across 152 model configurations. 152 is the number of models in the results file (Elicitation and Scaffolding). ^f6
- Ceiling: "The known per-task upper bound is 94.78%" (Performance Ceilings/Floors). Contamination as of 10 August 2026: "23.5% of tasks public", "0% of solutions public" (rubric). There is no human baseline. ^f7
- Shortcuts: "Of the hidden tasks, two have known shortcuts, which GPT 6 Astra (max) is able to exploit" (Limitations). ^f8

## Views

- **Epoch AI: trust high scorers within narrow bounds.** "A high scorer can be trusted to: understand a stated data/problem description, select and implement a reasonable PyTorch architecture, and achieve high accuracy under a tight and disclosed compute budget with multiple attempts" on an unseen problem formulation. However, "The benchmark does not assess whether this capability extends to general adaptive ML engineering on unfamiliar problems and datasets" (Interpretation). ^v1
- **Epoch AI on best-of-five:** it "inflates the score relative to any deployment where a model must commit to one answer" (Interpretation, Potential confounds). ^v2
- **Epoch AI on the system prompt:** saying "you have several iterations" instead of five "biases results against models that assume they will have more time to explore" (Potential confounds). ^v3
- **Epoch AI on 'weird':** "‘Weird’ primarily describes the task formulations rather than the underlying ML methods", and the datasets are "a mixture of known and novel, not exclusively novel as described by the benchmark" (Task Analysis). ^v4

## Summary

Epoch AI reviewed WeirdML v2, Håvard Tveit Ihle's benchmark of unusual machine-learning tasks, and rated it "Verified", meaning it passed Epoch's scoring threshold.

In WeirdML v2, a model writes PyTorch code for a described dataset. The code runs on one GPU for at most 120 seconds, with feedback after each of up to five submissions, and the best submission counts. Seventeen tasks are scored, and thirteen are hidden. Epoch inspected all 19 tasks, including the private ones and two dropped tasks.

Epoch says the benchmark mainly measures implementation. Two of its four stated goals, understanding the data and learning from feedback, are not separately tested. Some prompts state the very properties the model is supposed to discover. Best-of-five scoring inflates scores relative to committing to one answer, and Epoch notes it even raises the effective chance floor.

Other observations:
- Execution time and accuracy correlate strongly (r = 0.88), with the causal direction unclear.
- Several costly models have only two runs.
- Two hidden tasks have exploitable shortcuts.
- The creator's separate agentic experiment, in which models drive coding agents with 20M-token budgets, raised scores. There, models learned to train outside the timed window.

The "Verified" label means the scores are a sound measure of a narrow skill: quickly implementing a reasonable ML solution under a disclosed budget with several tries. They do not measure autonomous ML research. The review's independence is also weakened by Epoch's hosting, funding and later hiring links to the creator.

## Key numbers

- 17 scored tasks, 13 hidden; 19 inspected (Task Analysis).
- 120 s per submission on a TITAN V; 5 submissions; best counts (Elicitation and Scaffolding).
- ~5 runs per model; 2 for o3-pro, Claude-4-opus, GPT-4.5 (rubric).
- 152 models in the public results file at review time (Elicitation and Scaffolding).
- r = 0.88 between log median execution time and accuracy (Additional Results).
- Known per-task upper bound 94.78%; estimated ceiling 80–100% per task; floors 8–50% (Performance Ceilings/Floors; rubric).
- 23.5% of tasks public; 0% of solutions public (rubric, as of 10 August 2026).

## Methods and limits

- The review is a single unsigned assessment, with later edits after its stated date.
- Epoch's links to the creator are disclosed only in part on the page: the hire is mentioned, but the Hub inclusion and v3 funding appear only on the creator's site.
- The "Verified" verdict concerns scoring defects. Construct validity is discussed but does not decide the verdict.
- The 94.78% upper bound is the best observed score, not a mathematical ceiling. The creator's agentic page gives 92.3%, and neither page dates its figure.
