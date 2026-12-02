---
type: source
kind: report
title: "TextQuests – Benchmark review"
author: ["Epoch AI"]
issued: 2026-08-10
publisher: "Epoch AI"
link: "https://epoch.ai/benchmarks/textquests/review"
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

# TextQuests – Benchmark review

**Provenance.**
- One of Epoch AI's Benchmark Reviews, marked "Reviewed: Aug. 10, 2026", with verdict "Flawed".
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full page text: Methodology, Findings, Representative Errors, the per-game Errors table, the rubric text and notes, the Disclaimer and the footnotes.
- The rubric's selected statuses did not come through in the extracted text. The games were not replayed.
- The benchmark paper is a separate work: [[TextQuests - How Good are LLMs at Text-Based Video Games]].
- The dot mentioned secondary reports of a developer reply. None is linked on the page, and none was read.

**Who is behind it.**
- Credited to "Epoch AI"; the reviewers are unnamed. The page names the benchmark creator as "Center for AI Safety (Long Phan, Mantas Mazeika, Andy Zou, Dan Hendrycks)".
- Epoch says it contacted the developer before launch and will link any response. None is linked.
- The audit used a commercial model: "Using Claude Fable 5.1, we audited each of the 25 games", followed by human validation.
- Epoch runs its own benchmarks and has a stake in review standards. No funding statement appears on the page.

## Facts

- Method: "Using Claude Fable 5.1, we audited each of the 25 games and the 327 checkpoints by replaying the walkthrough", then "validated each error through human review and localized step-by-step walkthroughs" (Methodology). The walkthroughs range from 82 to 604 steps (Methodology). Original audit, August 2026. ^f1
- Metric mechanics: when a checkpoint fires, its fixed percentage is compared with current progress and the higher is kept. So "The game progress is therefore the percentage associated with the highest checkpoint reached" (Methodology). ^f2
- Order effect: in Hollywood Hijinx, exploring the downstairs wing first gives 40% progress, while exploring the upstairs wing first gives 50%, for similar work (Findings). ^f3
- Inert checkpoints: "we identified 35 of these inert checkpoints across 17 games". These are checkpoints that fire after a higher one and so do not change the score (Findings; note 7). ^f4
- String matching: the Zork II 5% checkpoint should require both lamp and sword but only checks "lamp: Taken". "get sword" then "get lamp" scores 0% ("correct answer marked incorrect"), while "get lamp and tunnel" scores 5% (Findings). ^f5
- Trinity: "The game Trinity’s walkthrough is 604 steps; if the agent is limited to 500 steps, then following the walkthrough can only achieve a score of 71%". "It remains unvalidated whether a shorter solution that does not rely on preexisting game knowledge or luck is possible" (Representative Errors). Trinity's 100% checkpoint also fires "for cutting both the correct and the incorrect wire" (Representative Errors). ^f6
- Missing materials: some games need maps or "feelies" that the agent never sees. For example, Cutthroats coordinates "exist only on wrecks-map.jpeg", and Sherlock lacks feelies_text.txt (Representative Errors). ^f7
- Totals: "74 / 327 (22.6%)" checkpoints have errors: 22 impossible, 12 correct-marked-incorrect, 23 incorrect-marked-correct and 35 inert, giving "92 findings on 74 distinct checkpoints" (Errors table). The 22.6% is a share of checkpoints, not of games. Witness is the only game with zero errors. ^f8
- Leaderboard state: the "Best model: 2/25 completions without clues, 13/25 with clues". Statistical adequacy: "1 runs/model". As of 10 August 2026, 100% of tasks and solutions are public (rubric, Evaluation Quality). ^f9
- Harm was not assessed, but Epoch notes it is "additive over the steps taken so it is correlated with progress". It also notes that TextQuests reports only the "bad"/"others" category of the Jiminy Cricket annotations (note 1). ^f10

## Views

- **Epoch AI: the headline metric misrepresents progress.** "this metric is flawed because it does not correctly account for the nonlinear nature of these games", so "the leaderboard may not consistently reflect overall progress toward completing the game" (introduction). On how common order effects are: "since it is an unavoidable result of the scoring methodology, we expect it to be pervasive" (Findings). ^v1
- **Epoch AI's proposed fix:** "give each checkpoint a number of percentage points to add to the game progress, rather than assigning it the max percentage associated with any checkpoint achieved" (note 2). ^v2
- **Epoch AI on budget:** the paper's 500-versus-800-step ablation "show[s] performance is still improving", and the budget is insufficient for one game, Trinity (rubric, Evaluation Quality). The paper's authors called the extra gain "minimal". ^v3
- **Epoch AI expects more inert checkpoints**, since "investigating more walkthroughs would identify additional checkpoints that can be inert" (note 3). ^v4

## Summary

Epoch AI reviewed TextQuests, the Center for AI Safety benchmark of 25 Infocom text adventures, and rated it "Flawed".

The central objection is to the metric. A game's score is the highest checkpoint percentage the agent triggers. Because the games are nonlinear, the order in which an agent happens to explore can change the score for the same amount of work (40% vs 50% in Hollywood Hijinx). Agents that skipped necessary objectives can also score the same as agents that completed them. Epoch counted 35 such "inert" checkpoints along the provided walkthroughs and expects more on other routes.

Epoch also replayed walkthroughs, with Claude Fable 5.1 and then human validation, and found implementation defects:
- string matching on parser output that fires wrongly or fails to fire;
- tasks that need maps or package materials the agent never sees;
- a Trinity walkthrough longer than the 500-step cap.

In total, 74 of 327 checkpoints (22.6%) have at least one problem.

Some findings are clear grading defects, such as a completion checkpoint that fires for either wire. Others reflect a judgment about what "progress" should mean, notably the inert checkpoints. The review does not re-score models or say how rankings would change.

The review means TextQuests percentages should not be read as fractions of a game completed. Comparisons should use completed-game counts or corrected scores, with the version, step budget and clue setting attached.

## Key numbers

- 25 games, 327 checkpoints audited (Methodology).
- 74/327 (22.6%) checkpoints with errors; 92 findings: 22 impossible, 12 correct-marked-incorrect, 23 incorrect-marked-correct, 35 inert (Errors table).
- Walkthroughs 82–604 steps (mean 270, median 254); cap 500 (Methodology; Representative Errors).
- Trinity capped at 71% when following the walkthrough (Representative Errors).
- Best leaderboard model: 2/25 completions without clues, 13/25 with clues; 1 run per model (rubric).

## Methods and limits

- The audit follows the provided walkthroughs, so it finds defects on those paths only.
- Model-assisted replay may miss errors, and its human validation is not described in detail.
- The 22.6% mixes outright grading errors with construct objections (35 inert checkpoints).
- Epoch calls this "a partial review", which stopped once its threshold was exceeded (Disclaimer).
- No corrected leaderboard is offered.
