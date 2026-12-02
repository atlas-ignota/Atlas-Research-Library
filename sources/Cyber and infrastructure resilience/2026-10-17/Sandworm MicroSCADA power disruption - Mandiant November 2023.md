---
type: source
kind: post
title: "Sandworm Disrupts Power in Ukraine Using a Novel Attack Against Operational Technology"
author: ["Proska, Ken","Wolfram, John","Wilson, Jared","Black, Dan","Lunden, Keith","Kapellmann Zafra, Daniel","Brubaker, Nathan","McLellan, Tyler","Sistrunk, Chris"]
issued: 2023-11-09
publisher: "Mandiant / Google Cloud Blog"
link: "https://cloud.google.com/blog/topics/threat-intelligence/sandworm-disrupts-power-ukraine-operational-technology"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-grid cyber incident reporting and observed impacts"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Sandworm Disrupts Power in Ukraine Using a Novel Attack Against Operational Technology

**Provenance.** Read the incident summary, technical analysis and hardening guidance in helper text; legacy mandiant.com version redirects here. Full reproduction was not made; see the dated acquisition status below.

**Who is behind it.** Mandiant responded; UK programme funded it; SBU contributed. Commercial participant account.

## Facts

- Intrusion: "on, or prior to, June 2022"; entry unknown (Incident Summary). Original; as of 2023-11-09. ^f1
- SCADA access potentially "up to three months"; September 23 script timestamp concerns development (Incident Summary). Original; as of 2023-11-09. ^f2
- 2022-10-10: hypervisor/ISO autorun/native scilc.exe execution; outage reported, commands "unrecoverable", breaker opening inferred (Lateral Movement; Incident Summary). Original; as of 2023-11-09. ^f3
- 2022-10-12: IT wiping "did not impact" hypervisor/SCADA VM (Incident Summary). Original; as of 2023-11-09. ^f4
- Reconstructed "anti-virus logs" support retrospective execution analysis (Lateral Movement). Original; as of 2023-11-09. Not first detection. ^f5
- SCIL-API "disabled-by-default" since v9.4/2014 (Appendix A). Product-history statement; as of 2023-11-09. ^f6

## Views

- Mandiant cannot establish missile coordination; recommends updates, authentication, segmentation, central logging and restricted SCIL access (Threat Activity; Appendix A). Adoption unverified. ^v1

## Summary

Legitimate control software enabled disruption; exact payload uncertain.

## Key numbers

f1–f4 separate access, development and disruption dates.

## Methods and limits

Artifact reconstruction; undisclosed victim. No customer count, first-alert time, switching sequence, restoration completion or verified later changes.

## 2026-10-17 — codex-2 — gpt-6

Full-text unavailable: the complete article was retrieved, but no permitted full-reproduction route was established for this Google Cloud Blog edition. Its page has no Creative Commons notice; the documentation licence was not transferred to the blog. No confidentiality notice was identified. The original article remains the reading route. ^ft-c2-20261017-2
