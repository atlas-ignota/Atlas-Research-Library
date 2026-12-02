---
type: "source"
kind: "dataset"
title: "UGC AI Visibility Trends"
author: ["Ahrefs"]
issued: "2026-10-15"
publisher: "Ahrefs"
link: "https://ahrefs.com/benchmarks/ugc-citations"
tier: 2
bib: "page"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Grokipedia sourcing, framing and correction"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# UGC AI Visibility Trends

**Provenance.** Public vendor benchmark, updated October 15 with observations dated October 14, 2026. Read rendered text and the public HTML’s embedded initialData JSON; extracted Grokipedia rows were checked against their platform, date, cited series and trackedResponses denominator.

**Who is behind it.** Ahrefs sells Brand Radar, the product behind the benchmark. These are vendor-monitored search-derived questions, not a representative sample of user conversations. Its September methods page describes questions sent to default web models without stored user context: https://help.ahrefs.com/en/articles/11064852-what-is-brand-radar-and-how-to-use-it .

## Facts

- Original vendor snapshot: page says "Responses collected on Oct 14, 2026" and distinguishes "Found-in %" from "Cited %" (benchmark header and chart tabs). Figures below use cited data, not merely textual mentions. ^f1

- Original October 14 "Cited" series counts: Google AI Overviews 153 citation-bearing responses / 8,012,306 tracked (0.00191%); Google AI Mode 31 / 2,410,563 (0.00129%); Copilot 8,720 / 459,491 (1.89775%). Values come from each platform’s Grokipedia cited series and same-date trackedResponses; Copilot’s topCited row independently displays cited=8720. ^f2

- Original October 14 monitored zeros: ChatGPT 0 / 550,354 tracked responses, Gemini 0 / 340,656, Perplexity 0 / 1,319. Perplexity’s October 9–14 collection has a "thin" flag in the embedded source data. These zeros describe this vendor sample and day, not universal absence of Grokipedia citations. ^f3

- Coverage metadata: Grok collection stopped May 22, 2026, so the October zero has no observed-response denominator and is missing coverage. The page warns "tracked-prompt coverage grows over time" (trend explanation), making absolute counts unsuitable for naive comparisons across dates. ^f4

## Views

- Ahrefs presents shares of tracked responses as more comparable over time than absolute counts. That addresses expanding coverage, but does not establish a stable representative prompt distribution; cross-platform differences can also reflect differing samples. ^v1

## Summary

The benchmark supplies a current counterpoint to early reports that multiple systems cited Grokipedia. Its public HTML retains separate found-in and cited series and their daily denominators, allowing the distinction to be preserved. On October 14, Copilot shows a much higher observed citation share than Google’s two surfaces, while the monitored ChatGPT, Gemini and Perplexity sets contain no citations. Grok is unobserved after collection stopped.

Those differences are evidence about the measurement panel. They are not usage-weighted estimates across all real chatbot traffic, and they cannot establish a platform-wide ban or prove that a particular user would never see a citation. The daily observation also differs from the March blog’s unspecified aggregate window. For subsequent updates, preserve the embedded data and collection-status fields, since a live dashboard may change and a missing platform can otherwise look like a meaningful zero.

## Key numbers

| Platform, October 14 | Cited responses | Tracked responses | Cited share |
|---|---:|---:|---:|
| Google AIO | 153 | 8,012,306 | 0.00191% |
| Google AI Mode | 31 | 2,410,563 | 0.00129% |
| Copilot | 8,720 | 459,491 | 1.89775% |
| ChatGPT | 0 | 550,354 | 0% |
| Gemini | 0 | 340,656 | 0% |
| Perplexity, thin coverage | 0 | 1,319 | 0% |
| Grok, collection stopped | unavailable | 0 | unavailable |

## Methods and limits

Original JSON fields rather than flattened chart text determine numerator/denominator alignment. Shares calculated from those fields. Questions come from vendor search data; sample sizes differ by system, coverage changes and thin/gap flags matter. No claim of worldwide user incidence or direct visitation. The snapshot is an update date, not the dataset’s original publication date.
