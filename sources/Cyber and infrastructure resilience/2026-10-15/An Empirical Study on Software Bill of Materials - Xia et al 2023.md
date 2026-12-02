---
type: source
kind: paper
title: "An Empirical Study on Software Bill of Materials: Where We Stand and the Road Ahead"
author: ["Xia, Boming","Bi, Tingting","Xing, Zhenchang","Lu, Qinghua","Zhu, Liming"]
issued: 2023-01-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2301.05362"
arxiv: "2301.05362"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# An Empirical Study on Software Bill of Materials: Where We Stand and the Road Ahead

**Provenance.** Read methods and SBOM consumption/validation findings in arXiv v3, February 7, 2023, accepted ICSE 2023 camera-ready; bib returns initial January 13 preprint date. Found through empirical SBOM searches.

**Who is behind it.** CSIRO Data61 and Australian university researchers. Practitioner recruitment included professional contacts, social media and GitHub; adoption-community selection limits generalization.

## Facts
- Study reports "17 interviewees and 65 survey respondents" across 15 countries (Abstract). As of v3; original research, not incident telemetry. ^f1
- 13 interviewees raised inadequate validation; finding says "SBOM data validation is generally neglected" (§IV-A). As of v3; original qualitative analysis, not a measured SBOM error rate. ^f2
- 75.4% agreed consumption tools were limited: "SBOM generation is ahead of SBOM consumption" (§IV-B2, citing I17). Original respondent opinion, not measured time savings. ^f3

## Views
- Authors call for better generation, consumption and sharing tools (§VII); confidence not quantified. ^v1

## Summary
Supports the distinction between producing inventories and using validated inventories during response; no incident completion-time estimate.

## Key numbers
- 17 interviews, 65 survey respondents; 13 validation concerns; 75.4% agreement on consumption-tool limitations (f1–f3).

## Methods and limits
Exploratory interviews plus Likert survey, not a Log4j user/nonuser outcome comparison.
