---
type: source
kind: post
title: "Coding-agent spending by OpenAI researchers is doubling roughly every month"
author: ["Edelman, Yafah", "Emberson, Luke"]
issued: 2026-10-05
publisher: "Epoch AI"
link: "https://epoch.ai/data-insights/openai-coding-agent-spending"
accessed: 2026-10-12
license: "CC BY (page: \"free to use, distribute, and reproduce provided the source and authors are credited\")"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Frontier-lab research automation, measurement and control"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Coding-agent spending by OpenAI researchers is doubling roughly every month

**Provenance.** An Epoch AI "Data Insight" dated 5 October 2026. The browser title differs from the heading: "Coding-agent use at OpenAI is doubling roughly every month". The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole page and checked every quote: the weekly data table, "Learn more about this graph", Data, Analysis, and Assumptions and limitations. The CSV was not downloaded.

The data come from OpenAI's post "Research acceleration: The view inside OpenAI" (6 September 2026, https://openai.com/index/research-acceleration-view-inside-openai/). openai.com returned 403, so the importer read that post through a Wayback capture of 10 October 2026. Its headline figures match Epoch's. Its "View methods" panels did not render in the capture, so OpenAI's methodology is known here only through Epoch's paraphrase.

**Who is behind it.**
- Yafah Edelman and Luke Emberson of Epoch AI, a research organisation that tracks AI trends.
- Epoch has no independent access to the data. It extracted the numbers from OpenAI's charts and fitted trends to them.
- OpenAI, the original source, is not neutral. Its post frames the data as progress toward "an automated AI researcher" and recursive self-improvement (RSI).
- No funding statement appears on the Epoch page.

## Facts

- Level and growth: "the median researcher’s daily coding-agent usage, valued at API prices, rose from under $1 in January 2026 to $601 by mid-August", with "the 90th percentile researcher spending over $7,000 per day by mid-August" (opening). The week ending 2026-08-15 shows a median of $601.25 and a 90th percentile of $7,047.13 (weekly table). Epoch repeats OpenAI's data. OpenAI's own wording is "more than $600 per day of inference at API prices" and "more than $7,000 of tokens per day". ^f1
- These are API-equivalent values, not cash spent. "Usage is valued at retail API prices as of September 3, 2026, using the processing tier most similar to the internal deployment" (Data; Epoch paraphrasing OpenAI's method). So "they do not measure OpenAI’s actual expenditures" (below chart). ^f2
- Who and what is counted (Data):
  - "researcher" is "defined broadly as any member of the research organization, including employees who build research infrastructure or manage research projects";
  - "Only product surfaces corresponding to interactive usage are included; programmatic automations such as Codex exec are excluded";
  - "OpenAI includes researchers with no usage when calculating daily percentiles". ^f3
- The percentiles are cross-sectional: "The median and 90th percentile are cross-sectional statistics computed over all researchers each day, so they do not track a fixed group of people" (Assumptions and limitations). ^f4
- Trend fitting: Epoch fits a simple trend and "a continuous piecewise-linear trend with one fitted breakpoint" to the log of each series. It requires "at least five observations in each segment" and picks the model with the lower BIC (Analysis). The breakpoint model wins for both series. Recent doubling times are "34 and 27 days" for the median and the 90th percentile; the 90% intervals are 29–42 and 26–30 days (Analysis table). ^f5
- Annualised at API prices: "about $160,000 per year for the median researcher and about $2 million per year for the 90th percentile researcher, assuming 260 working days per year" (Analysis). ^f6
- Verification: "These data are self-reported by OpenAI and cannot be independently verified" (Assumptions and limitations). ^f7

## Views

- **Edelman and Emberson: the growth cannot last long.** "Such rapid growth is probably unsustainable: if the recent growth in our preferred models continued for another year, annualized run rates would reach about $185 million for the median researcher and $2.3 billion for the 90th percentile researcher" (Analysis). ^v1
- **Epoch: power users already consume about a researcher's salary in inference.** At $7,000 a working day, a 90th-percentile researcher's usage "would amount to around $2 million per year, which is comparable to or greater than the cost of employing a researcher" (below chart). ^v2
- **OpenAI (original post): usage is not the same as progress.** OpenAI says "the overall pace of progress likely won’t keep pace with these specific metrics". It adds that the findings "are consistent with the broader impression many of us have internally that agentic tools are meaningfully accelerating research progress" (section introduction). This is an impression, not a measured effect. ^v3

## Summary

Epoch turns two OpenAI charts into growth rates. From January to mid-August 2026, the daily coding-agent usage of OpenAI's median "researcher", valued at API list prices, went from almost nothing to about $600. The 90th percentile reached about $7,000. A single-breakpoint exponential fit gives recent doubling times of about a month (34 days for the median, 27 for the 90th percentile). Both series grew "several thousandfold" from their first positive January values.

Its limits are just as important:
- the numbers are OpenAI's own, read off charts;
- they are priced at retail API rates, not real cost;
- they cover interactive tools only;
- they count a broad "research organization", including infrastructure staff and managers;
- the median's early rise mixes adoption with intensity.

Nothing here measures research output. OpenAI's own post says progress will not keep pace with these usage metrics. Epoch itself judges the growth "probably unsustainable". Treat the doubling time as a description of the first eight months of 2026, not a forecast.

## Key numbers

- Week ending 2026-08-15: median $601.25 per day; 90th percentile $7,047.13 per day (weekly table).
- Recent growth: median 1.8× per month (doubling 34 days, 90% CI 29–42); 90th percentile 2.2× per month (27 days, 26–30) (Analysis table).
- Simple single-trend fits: median doubling 21 days (19–23); 90th percentile 24 days (23–26) (Analysis table).
- Annualised: about $160,000 (median) and about $2 million (90th percentile) at 260 working days (Analysis).
- One-year extrapolation, which Epoch calls unsustainable: about $185 million and $2.3 billion (Analysis).

## Methods and limits

- The data were extracted from published charts; Epoch had no raw data.
- Each weekly point is the average of daily cross-sectional percentiles. Zero-usage researchers are included, and the median's first two zero weeks are dropped from its fit (Data).
- The 90% intervals for the breakpoint fits come from a Gaussian log-error bootstrap, so they reflect model fit, not data uncertainty.
- Epoch notes "the breakpoint date and initial growth rate are less robust than the recent trend" (Assumptions and limitations).
- Usage at API prices says nothing about quality-adjusted research output, and OpenAI's metrics "cover most, but not all, usage".
