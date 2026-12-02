---
type: "source"
kind: "paper"
title: "Crowd prediction systems: Markets, polls, and elite forecasters"
author: ["Atanasov, Pavel","Witkowski, Jens","Mellers, Barbara","Tetlock, Philip"]
issued: "2025-04"
publisher: "International Journal of Forecasting"
link: "https://doi.org/10.1016/j.ijforecast.2023.12.009"
doi: "10.1016/j.ijforecast.2023.12.009"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Prediction market accuracy and aggregation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Crowd prediction systems: Markets, polls, and elite forecasters

**Provenance.** Peer-reviewed article, found by searching for markets versus forecaster aggregates on identical questions. Read the freely accessible 2024 in-press publisher PDF hosted at https://gwern.net/doc/statistics/prediction/2024-atanasov.pdf; bib verifies the final April 2025 journal publication. Other version: 2024 in-press edition, same work. Full text unavailable under library policy: plain "All rights reserved" and no reuse licence on the read PDF (p. 1). Bib's Elsevier text/data-mining user licence is not treated as a republication grant.

**Who is behind it.** Atanasov (IE University), Witkowski (Frankfurt School) and Mellers/Tetlock (Pennsylvania) are researchers of forecasting, aggregation and superforecasters. They analyze the Good Judgment Project/IARPA ACE tournament they helped conduct. This gives direct access to the records but is not an independent replication; the task is geopolitical/economic/public-health judgment, not modern commercial-platform trading.

## Facts
- Season 4 compares four groups on 136 resolved questions: elite/sub-elite × LMSR market/team prediction poll, using "average daily Brier score" (§2.3, p. 7). Original ACE 2011–2015 data analysis, read 2024 in-press edition. The question-duration median across seasons was 82 days; these are repeated daily forecasts of common targets. ^f1
- Elite crowds had a roughly 0.045-point lower Brier score, p<.001, interpreted as 21% improvement; system type's coefficient was −0.015, p=.13 (§3.1, p. 8). The main comparison found systems "did not differ significantly" (p. 8). Original mixed-effects analysis of the same 136 questions, not proof of exact equality. ^f2
- The markets use play-money contracts and an initial 10,000-unit endowment (§2.1, p. 5); the elite market-versus-poll comparison "did not feature random assignment" (§4 limitations, p. 13). Original design report, 2024 edition. ^f3

## Views
- Atanasov and colleagues recommend selecting accurate people and using LMSR markets or well-aggregated polls. They find CDA markets weaker than LMSR particularly on low-activity questions, interpreting this as consistent with automated liquidity helping thin markets. They do not claim that every market architecture or paid platform is equivalent. ^v1

## Summary
This study separates the quality of forecasters from the system used to aggregate them. Its main comparison uses Season 4 of IARPA's ACE tournament, with 136 resolved questions and four groups: 122 elite market traders, 139 elite poll forecasters, 404 sub-elite market traders and 430 sub-elite poll forecasters (Table 2, p. 6). Markets and polls issue forecasts of the same questions at the same daily time. Outcomes are assessed with average daily Brier scores, with logarithmic-score sensitivity checks and question-level random intercepts.

Elite crowds improve accuracy by approximately 21%, whereas the estimated difference between LMSR markets and team prediction polls does not reach significance (§3.1, p. 8). Poll aggregation varies from a simple unweighted mean to algorithms using recency, track record and extremization. The finding therefore does not imply a contest between prices and every possible poll aggregate. A complementary Season 3 comparison finds LMSR markets outperform CDA markets, particularly where few traders participate. Another analysis finds markets and polls similarly able to identify future high performers, although earnings rankings for less selective traders are less reliable across seasons than probability scores.

The setting is a structured play-money tournament. Elite participants self-select between the two systems, so the principal comparison is not a randomized causal estimate. Results are useful for choosing an aggregation mechanism and talent-selection policy but do not establish resistance to real-money manipulation, nor transfer automatically to thin specialist markets or very long-term events.

## Key numbers
- 136 common Season 4 questions; elite market/poll N=122/139, sub-elite N=404/430 (pp. 6–8).
- Elite accuracy improvement about 21%; system-type p=.13 in the main mixed model (p. 8).

## Methods and limits
- Average daily, sometimes multicategory/ordered Brier conventions differ from a binary 0–1 score; compare systems within this study rather than ranking it against platform averages.
- Top 2% prior-season performance defines elite status. Elite system assignment was not random.
- The CDA/LMSR results concern architecture and liquidity, not Polymarket/Kalshi brand effects or manipulative-volume prevalence.
