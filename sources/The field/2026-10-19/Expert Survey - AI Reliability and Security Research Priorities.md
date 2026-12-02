---
type: "source"
kind: "report"
title: "Expert Survey: AI Reliability & Security Research Priorities"
author: ["O'Brien, Joe","Dolan, Jeremy","Kim, Jay","Dykhuizen, Jonah","Sania, Jeba","Becker, Sebastian","Kraprayoon, Jam","Labrador, Cara"]
issued: "2025-05-27"
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.21664"
arxiv: "2505.21664"
bib: "verified"
tier: 1
license: "CC BY 4.0 (arXiv edition)"
accessed: "2026-10-19"
areas: ["The field"]
topics: ["Technical AI safety research agendas and priorities"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Expert Survey: AI Reliability & Security Research Priorities

**Provenance.** Read the original report's executive summary, methods, analysis framing and limitations; a parallel reader also read pp.5–26, taxonomy and appendix coverage explanations. [IAPS landing page](https://www.iaps.ai/research/ai-reliability-survey) is dated May 23, 2025; frontmatter uses verified May 27 arXiv deposit. Numeric score tables were skimmed but not visually checked, so exact row scores and comparative ranks are not represented here as verified facts.

**Who is behind it.** Authors at IAPS, Williams College, Harvard Kennedy School and Effektiv Spenden, plus independent researchers (cover). A purposively recruited expert survey intended to inform research funding. Respondents' own specialization and the authors' framing can affect priorities; anonymous responses prevent auditing conflicts or self-favoring ratings.

## Facts
- The taxonomy contains "105" subareas across 20 categories (Methods, pp.8–9). Original designed survey scope, not a count of active agendas, institutions or research teams. ^f1
- The online survey ran December 21, 2024–March 4, 2025; "515 researchers were invited" and 53 assessed at least one chosen subarea (pp.9–10). Original invitation/respondent counts. Participants chose topics corresponding to their expertise and could skip items. ^f2
- The importance prompt uses severe harm thresholds of "100 lives" or more than $10 billion economic impact (p.9; its inequality is strictly greater than either threshold). Original elicitation anchor, not a forecast of harm. ^f3
- The tractability prompt specifies "$10 million over the next two years" as an additional targeted investment (p.10). Original budget/horizon anchor, not an observed award or measured return. ^f4
- The authors define a "promise score" as mean importance multiplied by mean tractability, excluding 29 subareas with insufficient ratings (pp.11–12). Original analytical construction; it is not cost-effectiveness, causal impact or a workforce measure. ^f5

## Views
- Authors interpret results as favoring practical evaluations, forecasting, agent oversight and multi-agent work for near-term marginal research support, while some security/infrastructure work may require larger or longer programmes (pp.14–22). This is an inference from expert judgments under the specified framing, without a representative estimate of field-wide agreement. ^v1
- They call the findings directional given small and uneven response samples, rapid change and possible recruitment/network bias (pp.20–23). Missing ratings do not show low importance or low activity. ^v2

## Summary
The report adds an explicitly evaluative exercise to the field's descriptive maps. Researchers selected relevant branches of a literature-based taxonomy and rated agreement with importance and tractability statements on five-point scales. They were recruited from exemplar-paper authors, targeted literature searches and expert recommendations. The authors multiplied the two means to define promise, retaining subareas with at least three ratings on each dimension.

The broad taxonomy includes internal model understanding, oversight, robustness, evaluation and security infrastructure. Appendix A supplies descriptions and entry-point publications; those examples were added for readers and were not displayed to respondents. It is useful for identifying research questions and papers, but not a complete directory of organizations. The survey's 53 participants likewise describe the study sample rather than how many people work in these areas.

The quantitative ordering depends on a marginal $10 million, two-year intervention and a specific severe-harm threshold. Ratings can therefore disfavor important infrastructure or foundational work whose payoff requires larger budgets or longer horizons. Different subareas have different and sometimes very small response denominators. All fairness, accountability, ethics, privacy and non-LLM-system subareas lacked sufficient responses for quantitative retention (Appendix D, p.52). That omission measures survey coverage, not the promise or size of those research communities.

## Key numbers
105 subareas; 20 categories; 515 invitations; 53 respondents; 29 subareas excluded; tractability anchor additional $10 million over two years (f1–f5). The report prints a 10.6% response rate, but 53/515 is approximately 10.3%; neither figure is used as a new census statistic.

## Methods and limits
Purposive expert judgment, not empirical measurement of the benefit of grants. The p.12 text describes a mean-at-least-four filter on both dimensions, while extracted table entries include smaller tractability values; some narrative ranks also differ from table ordering. Because row/column alignment was not visually confirmed, these are issues to verify against the original table/data before using exact ranks, not corrected findings invented here. The title's priorities and the authors' promise measure must remain distinct from measured activity in [[Mapping Technical Safety Research at AI Companies]].
