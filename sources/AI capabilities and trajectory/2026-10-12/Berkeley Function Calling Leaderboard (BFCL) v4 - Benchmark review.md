---
type: source
kind: report
title: "Berkeley Function Calling Leaderboard (BFCL) v4 – Benchmark review"
author: ["Epoch AI"]
issued: 2026-09-10
publisher: "Epoch AI"
link: "https://epoch.ai/benchmarks/berkeley-function-calling-leaderboard/review"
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

# Berkeley Function Calling Leaderboard (BFCL) v4 – Benchmark review

**Provenance.**
- This is one of Epoch AI's Benchmark Reviews, which the site describes as "independent reviews of external AI benchmarks" using a shared rubric. The page is marked "Reviewed: Sep. 10, 2026".
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full page text: Methodology, Representative Errors, the Errors table with all 50 task IDs, the rubric text and the Disclaimer.
- The rubric's selected statuses (Pass/Flag) are visual and did not come through in the extracted text, so they are not recorded here. The tasks were not re-run.
- Related reviews: [[TextQuests - Benchmark review]], [[WeirdML v2 - Benchmark review]].

**Who is behind it.**
- Authorship is credited to "Epoch AI". The individual reviewers are not named.
- The page names the benchmark's creators as Huanzhi Mao, Raymond Tsao, Jingzhuo Zhou, Shishir G. Patil and Joseph E. Gonzalez.
- Epoch "attempted to reach out to the benchmark developer prior to launch". No developer response is linked.
- Epoch also runs its own benchmarks (the site menu lists Epoch Capabilities Index, MirrorCode and FrontierMath: Open Problems), so it has an institutional stake in how benchmark quality is judged. No funding statement appears on the page.

## Facts

- Verdict "Flawed". The headline is: "in a random sample of 50 tasks, we found defects that could affect accuracy in 24 (48%) of them" (introduction). Original audit, September 2026. ^f1
- Sample: "50 randomly selected questions from the 5,088 scored items", "stratified by each category’s weight in the final benchmark score". The weights are 10% non-live, 10% live, 10% irrelevance, 30% multi-turn and 40% agentic. That gave 5 tasks each from non-live AST, live AST and irrelevance, 10 each from memory and web search, and 15 from multi-turn (Methodology). ^f2
- "Category-specific defect rates ranged from 20% (non-live AST) to 70% (memory)" (Methodology). ^f3
- Definition: a task counts as defective when "a fully correct, instruction-following response could be marked wrong (false negative), or where a clearly incorrect response could be marked correct (false positive)" (Methodology). ^f4
- Wrong specification: in multi_turn_miss_param_143 the user asks to add Zeta Corp to a watchlist that already contains it. "If a model checks the watchlist first and ends up making no tool call, it will fail the turn entirely" (Representative Errors). ^f5
- Stale ground truth: the answer key for web_search_54 is Stuart McPherson, but McPherson "left Worth School in December 2025". So "A model that answers the question properly (retrieving the current headmaster) would get it wrong" (Representative Errors). ^f6
- Inverted irrelevance labels: irrelevance_228 asks for the time in Sydney and supplies get_local_time, but passes only if the model refuses to call any function. "Two of our five irrelevance samples were inverted in a similar way" (Representative Errors). ^f7
- Borderline items are counted as defects: "We include some dubious or brittle questions in our error count as well". One example is live_multiple_209-91-3, where setting include_status=true is rejected (Representative Errors). ^f8
- The Errors table lists 24 task IDs. By this importer's count, 22 carry a false-negative label and 6 a false-positive label (some carry both). The other 26 sampled IDs are listed as correct (Errors). ^f9
- Scope: "This is a partial review. We stopped inspecting once we discovered errors that exceeded our published threshold for a flawed benchmark" (Disclaimer). The threshold is that "≥20% of inspected sample† contains errors" (Rubric, Scoring). ^f10

## Views

- **Epoch AI: BFCL v4 is "Flawed".** The sampled defect share (48%) is far above the rubric's 20% threshold. Epoch's reasoning is that fixed answer keys of acceptable calls, which were "meant to give a precise and easily gradable signal of tool-use ability", can penalise sensible behaviour such as checking existing state first or retrieving current facts. The confidence rests on a 50-task sample. Epoch does not give an interval or a corrected leaderboard. ^v1
- **Epoch AI on brittle items:** where only some correct argument choices are accepted, "the answer key is clearly unreliable", even if the model can still get the item right (Representative Errors). ^v2

## Summary

Epoch AI reviewed BFCL v4, a widely cited function-calling benchmark. BFCL grades a model's tool calls by matching them against a fixed answer key. Epoch drew 50 tasks from 5,088, with the sample weighted by each category's share of the final score. Almost half (24) had a defect that could cause a correct response to be marked wrong or a wrong response to be marked right. Defect rates were highest in the agentic memory category (7 of 10) and lowest in non-live AST (1 of 5).

The examples are of different kinds:
- tasks whose specification is wrong (asking to add a stock that is already on the watchlist);
- answers that went stale over time (a headmaster who has since left);
- irrelevance items that reward refusing a tool that fits the request;
- brittle keys that reject reasonable optional arguments.

Most flagged items are false negatives, which would push scores down. A few are false positives, which push scores up.

The review is a threshold test. Epoch stopped once the defect rate crossed its "Flawed" line, and it does not estimate how model rankings or scores would change after correction. All 50 task IDs are published, so the audit can be checked.

This is direct evidence that tool-use scores mix model ability with answer-key problems. A model that checks state first or looks up current facts can be penalised. Scores should be read with the benchmark version and evaluation date attached.

## Key numbers

- 50 sampled of 5,088 scored items; weights 10/10/10/30/40% (Methodology).
- 24 of 50 (48%) defective (introduction).
- Category defect rates from 20% (non-live AST) to 70% (memory) (Methodology).
- 2 of 5 irrelevance samples inverted (Representative Errors).
- Threshold for "Flawed": ≥20% of the inspected sample (Rubric).

## Methods and limits

- With five tasks in three categories, per-category rates move 20 points for each task.
- "Could affect accuracy" means a misgrade is possible. Epoch did not show how often actual model outputs were misgraded.
- Some counted defects are judgment calls ("dubious or brittle"), not clear errors.
- The reviewers are unnamed, and no inter-rater agreement is reported. The answers to web-search tasks drift with time, so the defect count depends on when the review was done.
- The rubric statuses were not visible in the text read.
