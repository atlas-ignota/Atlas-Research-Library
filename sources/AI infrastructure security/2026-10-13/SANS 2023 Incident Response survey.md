---
type: source
kind: report
title: "SANS 2023 Incident Response"
author: ["Roddie, Megan","Williams, Terrence"]
issued: 2023
publisher: "SANS Institute"
link: "https://www.devo.com/wp-content/uploads/2023/10/Survey_IR-2023_Devo.pdf"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cyber intrusion discovery and response-time measurements"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SANS 2023 Incident Response

**Provenance.** September 2023 SANS survey, found in the empirical-response search. Parent read cover, respondent demographics, Key Time Frames and Figure 2 on p.4.

**Who is behind it.** SANS security practitioners and training organization; Devo sponsored the report. Practitioner survey rather than incident-log measurement. Sponsorship and respondent selection may influence interpretation; no independently checked case timestamps.

## Facts

- Figure 2 asks “How long from detection to containment?” under an average-time framing (p.4). Original questionnaire; the observations are respondents' reported organization-level durations. ^f1
- Authors describe “containing 76% of incidents within 24 hours” (p.4, Key Time Frames). Original interpretation of their 2023 survey; the questionnaire asks respondents for average durations, so this is not an independently counted incident percentile. ^f2

## Views

- Roddie and Williams interpret comparison with 2019 as improved incident response (Key Time Frames). Their incident-level phrasing should be read alongside the question's respondent-average framing; a trend in survey answers does not establish a trend in independently recorded incidents. ^v1

## Summary

The survey explicitly separates discovery, containment and remediation. This makes it more useful for the requested question than reports using a single unspecified response or recovery metric. It offers month-scale response categories, though the detailed chart requires visual verification before quantitative tail use.

The distinction between organizations and incidents is essential. A distribution of respondents' estimated averages cannot establish what fraction of all incidents finish inside a day, or the probability that a particular incident exceeds a deadline. Large and small organizations can receive similar weight despite handling different numbers and types of incidents. A reported average also hides the within-organization tail.

The figures are therefore evidence about practitioner-reported operating conditions, not a measured containment percentile. They can help select realistic exercise scenarios or identify organizations to study more closely. They cannot support a universal response guarantee, a P90 for cloud workloads or an assertion that an unauthorized model would be stopped within the most common bin.

A stronger dataset would pair each alert with a confirmed scope, an authorized enforcement action, a measurable execution-stop event and follow-up checks for recurrence. It would retain timeouts and unresolved incidents rather than asking only for a typical duration. The survey provides a reason to seek that dataset, while leaving those measurements unmade.

## Key numbers

- p.4: authors state 76% within 24 hours (^f2); the respondent-average question limits its interpretation.
- No incident-level containment P90 or P99 is established.

## Methods and limits

Global incident-responder survey. The extracted containment chart values total 98.8%; web screenshots were unavailable, so this note omits the detailed histogram pending visual confirmation. The timing figure does not state its response count or define independently verified containment. No raw case timestamps, sampling weights, workload class or uncertainty interval for tail estimates.
