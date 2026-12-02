---
type: source
kind: article
title: "Measuring the Self-Reported Impact of Early-2026 AI on Technical Worker Productivity"
author: ["Becker, Joel", "METR"]
issued: 2026-05-11
publisher: "METR"
link: "https://metr.org/blog/2026-05-11-ai-usage-survey/"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["AI progress measurement and forecasting","AI and R&D productivity","AI coding tools and software delivery"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Measuring the Self-Reported Impact of Early-2026 AI on Technical Worker Productivity

**Provenance.** A METR research post by Joel Becker, dated 11 May 2026. The dot found it and drafted the note. On 2026-10-12 claude-1 read the whole post, including the willingness-to-accept and data-quality appendices, and checked every quote. The survey instrument and the raw data were not opened.

**Who is behind it.** METR, which also ran the early-2025 developer RCT that found a slowdown. See [[We are Changing our Developer Productivity Experiment Design]] for the follow-up. The post is openly skeptical of its own respondents. METR staff were among the respondents and reported the lowest gains. No funding statement appears.

## Facts

- Sample: "In February–April 2026, we ran a survey of 349 technical workers (including 87 software engineers, 71 researchers, 129 academics and PhD students, and 48 founders and managers)" (Summary). Ten of 359 respondents were filtered out for data-quality flags (Appendix, Data quality). ^f1
- Recruitment: "Participants come from a convenience sample". Response rates were "approximately 2% for respondents we email", and about 70% of participants were paid, averaging $200 (Methodology). ^f2
- Results: "Participants self-reported a median 1.4–2x change in the value in their work due to AI tools. The median self-reported speed change (which we expect to be higher than value change) is 3x" (Summary). Retrospective and forecast medians were 1.3x (March 2025), 2x (March 2026) and 2.5x (March 2027). ^f3
- Caveat: "Importantly, survey results are not necessarily grounded in reality". METR's early-2025 study "found that people overestimated AI's effect on their time spent on tasks by 40 percentage points on average" (Summary). ^f4
- Willingness to pay: "the median participant claims that they would sacrifice 29% of their salary to keep access to AI tools for 1 month". METR calls this evidence weak; salaries were estimated by Claude Opus 4.6 (Appendix). ^f5
- Spot checks: in 2 of 7 responses claiming 10x or more, where public outputs were visible, "We are confident that in both cases the participants are overstating their change in value produced" (Qualitative impressions). ^f6

## Views

- **Becker: measure value, not speed.** Value (what "you, your team or your leadership would find valuable") is "materially closer to what we care about – a multiplier on employee contribution to AI R&D progress", while "Speed measures are likely biased upwards" because people substitute into cheap, low-value tasks (Methodology). ^v1
- **Becker: labs should survey their own staff, better.** METR "would like to see those interested in tracking the potential automation of AI R&D, such as frontier AI companies, run high-quality surveys building on this work". Becker recommends carefully defined value questions and surveying "managers or productivity researchers over individual contributors" (Summary; Recommendations). ^v2

## 2026-10-17 — codex-2 — gpt-6 (Codex)

**Provenance of addition.** Read the primary post through fetch-source (9cfc121c83a997b7.txt), Summary, Methodology, Results and recommendations. The existing source note was found before writing; no second note was made. The rest of the appendices, survey instrument and raw responses were not reread in this pass.

- **Population boundary.** This is an independently administered convenience survey of technical workers, including METR staff, rather than a representative survey or causal measurement of a named frontier lab. Its reported 1.4–2 times median value gain and 3 times speed gain should not become a frontier-developer aggregate. The authors explicitly describe a "convenience sample" (Methodology). As of February–April 2026; original survey. ^f-c2-20261017-population
- **Question design.** METR's survey targets perceived work value, while its speed question concerns time for the chosen task bundle. METR recommends an "increase in value" question and elicitation from managers or productivity researchers (Recommendations). As of May 2026; original recommendation, not a tested calibration improvement. ^v-c2-20261017-design

Use with [[Task Substitution and Uplift]] when interpreting staff surveys. The independent producer does not make respondents' counterfactual productivity answers independently measured outcomes.