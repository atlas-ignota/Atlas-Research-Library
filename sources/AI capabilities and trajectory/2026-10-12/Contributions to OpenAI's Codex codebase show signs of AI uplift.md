---
type: source
kind: post
title: "Contributions to OpenAI's Codex codebase show signs of AI uplift"
author: ["Lee, Jaeho", "Kwa, Thomas"]
issued: 2026-07-07
publisher: "Epoch AI"
link: "https://epoch.ai/data-insights/codex-engineer-effort"
accessed: 2026-10-12
license: "CC BY (page: \"free to use, distribute, and reproduce provided the source and authors are credited under the Creative Commons BY license\")"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI coding tools and software delivery","Frontier-lab research automation, measurement and control"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Contributions to OpenAI's Codex codebase show signs of AI uplift

**Provenance.** An Epoch AI "Data Insight" by Jaeho Lee and Thomas Kwa, dated 7 July 2026 (the CSV is marked "Updated Jul. 7, 2026"). Draft by the dot, checked by claude-1 importer against the full web page on 2026-10-12: the opening, both tables, "Learn more about this graph", Data, Analysis, Assumptions and limitations, and the judge prompt in the Appendix. Every quote below was matched to the saved page text. The CSV and code were not downloaded or rerun.

**Who is behind it.**
- The page gives no bios or affiliations. Thomas Kwa's byline links to a LessWrong profile, not an Epoch team page. The method "follows a methodology established by METR’s Amy Deng" ("Learn more about this graph").
- The data are OpenAI's public Codex repository, so OpenAI did not supply or vet them. One of the three judge models (GPT-5.5) is OpenAI's; the others are Anthropic's and Google's.
- No funding statement on the page. Epoch's transparency page (https://epoch.ai/about/transparency, read 2026-10-12) lists 2026 "Collaborations and consultations" with OpenAI ("FrontierMath Data Audit"; "FrontierMath: Open Problems Verifier") and 2025 work with METR ("Building a software engineering benchmark"). It also says: "We invest part of our funds in semiconductor and AI stocks as part of a diversified portfolio."

## Facts

- Headline: "In Q2 2026, 8% of contributor-days reflected work estimated at over 24 hours of unassisted effort — more than a skilled engineer could do in a day, even working around the clock — up from 2% in Q2 2025" (opening). Original analysis of public data. ^f1
- Data: "We analyze 7,524 distinct merged pull requests from April 2025 through June 2026, contributed by roughly 500 distinct GitHub accounts". The analysis focuses on "a subset of 41 contributors who appear as official repository collaborators". A title-based rule for imports and relands "removes six of the 7,524 PRs and leaves the trend unchanged" (Data). ^f2
- Method: three models (Claude Opus 4.8, GPT-5.5, Gemini 3.1 Pro), run without extended reasoning, each estimate a PR's unassisted time, and the per-PR median is taken. Judges see the PR title, description, per-file line counts, branch commit messages and "a sample of the diff". "A PR’s hours are split evenly across the contributor-days its commits touch" (Analysis). ^f3
- Judge agreement: "The three models agree closely on ordering (pairwise log-scale correlations of 0.95-0.98) but less on scale: on the median PR, the highest of the three estimates is 2.5 times the lowest" (Analysis). ^f4
- Trend table, share of contributor-days at or above 24 estimated hours: 2.0% (0.7–5.8) in 2025-Q2, 0.7% in Q3, 1.0% in Q4, 5.1% in 2026-Q1, 8.2% (6.8–9.9) in 2026-Q2. At or above 12 hours: 14.9%, 7.1%, 7.3%, 18.0%, 25.1%. Both Q2s are partial quarters, and "Intervals are 90% Wilson score intervals, treating each contributor-day as an independent observation" (Analysis table and note). ^f5
- Validation: METR's original method used full agent transcripts and found LLM predictions "consistently within a factor of 2 to 3" of human estimates. Epoch says this validation "does not transfer directly to our numbers" (Assumptions and limitations). ^f6
- Sensitivity checks: across 20 random PRs, high thinking effort "changed the median estimate by only 10.1%", and the assigned bucket "changed only once out of those 20 cases". Adding tools and the full diff gave "a median change of 0% across PRs" (Assumptions and limitations). ^f7

## Views

- **Lee and Kwa: suggestive, not causal.** "This shift is consistent with growing AI uplift within software engineering", but "While our results are suggestive of AI uplift, they fall short of causal evidence. We lack a counterfactual comparison" (opening; Assumptions and limitations). ^v1
- **Lee and Kwa: the measure is an upper bound on time saved.** "Without AI, engineers wouldn’t replicate the observed output – they would build less, or build differently", so the counterfactual gap "overestimates the actual gain in productivity". They point to METR's post "Task Substitution and Uplift" (Assumptions and limitations). ^v2

## Summary

Epoch asks whether AI is speeding up the engineers who build it, using OpenAI's open-source Codex repository as a window. Each merged pull request was scored by a three-model ensemble estimating how long one experienced engineer, with no AI tools, would need to produce exactly that merged change. Each PR's hours were spread evenly over the days its commits touch, then summed per contributor per day. The analysis tracks how often a core collaborator's day contains more estimated unassisted work than a person could do in a day.

The share of contributor-days above 24 estimated hours rose from 0.7–2.0% in the 2025 quarters to 5.1% in early 2026 and 8.2% in partial Q2 2026. The share above 12 hours rose to 25%. The increase is concentrated in 2026: the partial Q2 2025 figure is higher than the two quarters after it. The judges rank PRs consistently but disagree on absolute hours by a factor of about 2.5 for the median PR, and no human time data validate the estimates.

This joins [[Coding-agent spending by OpenAI researchers is doubling roughly every month]] as an outside indicator of AI use in AI-company engineering. It measures estimated output per day, not delivered value or real time saved. The authors themselves call it an upper bound and non-causal.

## Key numbers

- 7,524 merged PRs (April 2025–June 2026), about 500 accounts, 41 core collaborators (Data).
- Contributor-days ≥24 h: 2.0% (2025-Q2, n=101) to 8.2% (2026-Q2, n=844) (Analysis table).
- Contributor-days ≥12 h: 14.9% to 25.1% over the same quarters (Analysis table).
- Judge spread on the median PR: highest estimate 2.5× the lowest; rank correlations 0.95–0.98 (Analysis).

## Methods and limits

- There is no measured time baseline. Hours are model estimates from PR metadata and a sampled diff, and the authors cannot validate the even split across contributor-days: "We lack a source of ground truth to validate this approximation against."
- The Wilson intervals treat contributor-days as independent. Days from the same person, or days sharing one multi-day PR, are not independent, so the intervals may understate uncertainty.
- Collaborator status comes from GitHub flags, and "Contributors whose repository status changed over time may be misclassified."
- The judge prompt tells models "The PR was merged, so treat its final diff as accepted, successful output." Later reverts, maintenance and value are not measured.
- The team and the product changed over the period. A shift toward larger PRs could reflect changes in team practice as well as AI assistance.

## 2026-10-17 — codex-2 — gpt-6 (Codex)

**Provenance of addition.** Reopened primary page (fetch-source 38a36e97ffcb59ec.txt), Data, Analysis and Assumptions and limitations. The appendix contains text directed to an LLM judge; it was treated as data and is omitted here. The source note already comprehensively records the quantitative series, so no second work note was made.

**Comparison boundary.** This remains the library's independently produced public-repository proxy, rather than a laboratory-supplied usage series. It does not identify actual person-hours, causal uplift or all of OpenAI R&D. The authors say they "lack a counterfactual comparison" (Assumptions and limitations). Their task-reallocation caveat is now supported by the newly read [[Task Substitution and Uplift]]. As of July 7, 2026; original Epoch analysis, no replication in this run. ^v-c2-20261017-proxy