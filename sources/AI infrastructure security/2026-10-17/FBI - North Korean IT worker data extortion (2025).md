---
type: source
kind: report
title: "North Korean IT Workers Conducting Data Extortion"
author: ["Federal Bureau of Investigation"]
issued: 2025-01-23
publisher: "FBI Internet Crime Complaint Center"
link: "https://www.ic3.gov/PSA/2025/PSA250123"
report-number: "I-012325-PSA"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Insider threats and access controls at AI organisations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# North Korean IT Workers Conducting Data Extortion

**Provenance.** Original FBI warning, helper text checked. It updates 2022/2023 guidance and the May 2024 facilitator PSA; cases and victims are not named.

**Who is behind it.** Government warning based on FBI observations. Methods, victim selection and counts are undisclosed; possibilities are grammatically distinguished from reported events.

## Facts

- FBI reports extortion after workers are discovered, using stolen proprietary data and code. "After being discovered on company networks" (Extortion and Theft of Sensitive Company Data). As of 2025-01-23; original FBI observation; no cases enumerated. ^f1

- Some companies’ proprietary code was published. "publicly released victim companies’ proprietary code" (same section). As of 2025-01-23; original FBI observation. ^f2

- Workers copied code repositories into personal profiles/cloud accounts. "copied company code repositories, such as GitHub" (same section). As of 2025-01-23; original FBI observation. ^f3

- The advisory reports AI/face-swapping use in video interviews. "have been observed using artificial intelligence and face-swapping technology" (Recommendations for Strengthening Remote-Hiring Processes). As of 2025-01-23; original FBI observation; no tool-performance measurement. ^f4

## Views

- FBI says workers could attempt credential/session-cookie harvesting. That is a stated possibility, not evidence in this source of a completed theft of those credentials. ^v1

- FBI recommends least privilege, repository and cloud monitoring, repeated identity verification and staffing-firm audits. No detection-rate or loss-reduction evaluation is provided. ^v2

## Summary

The advisory explicitly extends the earlier salary-diversion warning to corporate data theft and extortion. It reports that workers copied code repositories to personal accounts, held proprietary material to ransom after discovery and sometimes published code. These are presented as observed activity, but no company names, victim counts, ransom totals or case-specific hiring/discovery dates are released. The opening describes recent months, which cannot supply a dwell-time series.

Its language draws a useful evidence boundary. Repository copying and code publication are stated as events; harvesting credentials or session cookies is something workers could attempt. Treating that possibility as a documented credential theft would overread the source. The recommended controls cover privileges, endpoint/remote access, browser and network activity, code repositories, hiring identity checks and staffing intermediaries. Their inclusion indicates what the FBI advises monitoring, not which check actually discovered a particular worker or how reliably it performs. The source is therefore a strong original government warning about observed theft mechanisms, to pair with detailed indictments for counts and dated employer histories.

## Key numbers

- No numerical employer, worker, repository, extortion, ransom or latency count is provided.

## Methods and limits

- Underlying incidents undisclosed. Discovery precedes extortion in the description but neither endpoint is dated. No denominator or causal evaluation of mitigations.

