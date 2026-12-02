---
type: source
kind: report
title: "Mapping AI-enabled cyber threats: Insights from the LLM ATT&CK Navigator"
author: ["Guru, Kyla","Moix, Alex","Klein, Jacob"]
issued: 2026-06-03
publisher: "Anthropic"
link: "https://www.anthropic.com/research/attack-navigator"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Provider misuse investigations and access enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mapping AI-enabled cyber threats: Insights from the LLM ATT&CK Navigator

**Provenance.** Original Anthropic analysis spanning March 2025–March 2026; fetched and read for sampling, detection and scoring methods. The [announcement](https://www.anthropic.com/news/AI-enabled-cyber-threats-mitre-attack) describes the same study. Full text: Mapping AI-enabled cyber threats - LLM ATT&CK Navigator (June 2026) - Full text.

**Who is behind it.** Anthropic's investigators analyze accounts they investigated and banned. The company has privileged telemetry and an interest in promoting improved safeguards and its threat-analysis framework. The sample is conditioned on detection and investigator selection, not independently sampled misuse.

## Facts

- The analysis includes832 accounts observed March 2025–March 2026; they are “just a subset of those we investigated and banned” (Key findings/About dataset). As of June 3, 2026; original selected enforcement sample, not all bans, distinct people or all misuse. ^f1
- Accounts were found through “a combination of automated safeguards and investigations by our Threat Intelligence team” (About dataset). As of June 2026; original aggregate method, without per-account initiating signals or proportions by discovery route. ^f2
- The study maps 13,873 observations across 14 tactics and482 unique sub-techniques (Key findings/About dataset). As of June 2026; original investigator coding; technique observations are not additional account bans. Source wording: “13,873 observations of malicious activity” ^f3
- The score discussion says “our scores are not predictions of whether an attack will be successful” (Scoring). As of June 2026; original measurement definition, limiting interpretation as verified harm or stop outcomes. ^f4

## Views

- Anthropic argues orchestration differentiates high-risk actors more than raw technique count. It acknowledges improved threat detection may contribute to the observed trend toward more hands-on activity; no unbiased prevalence trend is established. ^v1

## Summary

This is a serial analysis of a year's worth of selected banned-account records rather than a collection of isolated anecdotes. Investigators summarize activity, map MITRE techniques and apply a risk score that combines threat, model contribution and actual or potential impact. It gives an explicit account denominator missing from most case reports, but832 is a retained subset with sufficient usable detail, not a provider-wide enforcement total.

For the current question, the study is most informative about ascertainment. Automated safeguards and investigations jointly generated the sample. Increased detection capability can change which cases enter it. The article sometimes shifts between accounts and actors without establishing one unique individual per account. Its scores and technique counts describe the observed workflows; they do not measure how rapidly banning occurred or whether operators lost every route to inference.

## Key numbers

- 832 selected banned accounts; March 2025–March 2026 (f1).
- 13,873 observations,14 tactics,482 sub-techniques (f3).
- No time-to-ban or post-ban recurrence distribution.

## Methods and limits

Retrospective provider-selected sample, investigator/automated summaries and risk scoring. No detection recall or false-positive estimate, casewise first-use/alert/suspension timestamps, unique-operator de-duplication or verified cessation study. The medium-risk-share trend is conditional on observed cases and should not be treated as a detection rate.
