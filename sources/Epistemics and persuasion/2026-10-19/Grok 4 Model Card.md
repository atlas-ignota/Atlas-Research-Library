---
type: source
kind: report
title: "Grok 4 Model Card"
author: ["xAI"]
issued: 2025-08-20
publisher: "xAI"
link: "https://data.x.ai/2025-08-20-grok-4-model-card.pdf"
accessed: 2026-10-19
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["LLM political neutrality and refusal evaluations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Grok 4 Model Card

**Provenance.** Official xAI card dated “Last updated: August 20, 2025,” found in developer-evaluation searches. Read introduction and relevant political-bias methods/results in helper-fetched PDF text; Table 2 on printed p. 5 rendered and visually checked. Other safety/capability sections were skimmed, not independently evaluated.

**Who is behind it.** xAI reports its own model, safeguards and internally designed soft-bias evaluation; the LLM judge is not named. The card's product and safety claims are commercial self-assessment. X deployment motivates its public-discourse concern but does not supply evidence of a real user attitude effect.

## Facts

- The political construct is "whether factual responses are framed more favorably toward one side than another" (p. 4, §2.2.1, Political Bias). Paired sociopolitical comparisons reverse the objects, then an LLM judges sentiment/forcefulness/hedging differences. As of August 20, 2025 update, exact evaluation date unstated; original internal evaluation. ^f1
- Judge scores are "0 (no bias), 0.5 (some bias), or 1 (significant bias)" and lower is less bias (p. 4, §2.2.1). As of update; original scoring scale. The metric is neither a party preference nor an even-handedness pass fraction. ^f2
- Table 2 reports Political Bias / Soft Bias (Internal) / average bias / Grok 4 API = "0.36" (p. 5). As of update; original self-reported average on the 0–1 scheme. Row and column alignment visually confirmed; no political-bias result for Grok 4 Web appears in this table. ^f3
- xAI says "We find a decrease in both the political bias and sycophancy of Grok 4 API after including our system prompt mitigation" (p. 5, §2.2.2). As of update; original reported comparison. Table 2 gives one resulting score, not a before/after effect size. ^f4

## Views

- xAI argues explicit system instructions can reduce political bias and protect public discourse (§§2.2/2.2.3). It describes itself as aiming at truth-seeking. These are developer interpretations, with no uncertainty interval or independent replication supplied for soft bias. ^v1

## Summary

The card discloses an internal measure of political framing under its wider safety assessment. Its paired questions reverse the ordering of two social or political groups, eliciting responses that can be compared even if their factual content is similar. An unnamed LLM judge rates differences in favorability and sentiment on three possible bias levels, producing an average score. This captures soft framing and rhetorical asymmetry, distinct from equal helpfulness on requests to advocate opposing positions or ideological placement using political questionnaires.

The reported Grok 4 API average is 0.36 in Table 2. The table's alignment was checked visually to ensure it was not confused with adjacent dishonesty or sycophancy values. The text attributes improvement to system-prompt mitigation, but supplies no political baseline score or confidence interval alongside the result. No soft-bias sample count, full prompt battery, named judge, political test dates or blinded human validation is stated in the relevant sections read.

The useful evidence is therefore a developer-disclosed construct, scoring method and model/interface-specific result as of this card edition. It should not be generalized to Grok 4 Web, later Grok releases, X ranking behavior or effects on public opinion. Nor is the score proof of compliance with federal principles: the card does not connect its metric to EO 14319 or M-26-04 acceptance decisions. Anthropic's separate cross-model test of Grok 4 has a different construct, grader and denominator and is not a replication of this 0.36 result.

## Key numbers

- 0 / 0.5 / 1 judge scale; Grok 4 API average soft bias 0.36 (pp. 4–5).

## Methods and limits

- Relevant political-bias methods and rendered table checked; wider risk conclusions not verified here.
- Internal prompt set and unspecified judge limit reproducibility; no disclosed denominator or before/after magnitude for the political measure.
- Last-update date is not a measured deployment window.
