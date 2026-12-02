---
type: source
kind: report
title: "The Latest Initiative of Intelligent Solution TOMONI® to Achieve Carbon Neutrality"
author: ["Tanaka, Toru","Kuroda, Yasuyuki","Endo, Itaru","Tsujii, Kazunori","Yoshida, Yuya","Kobayashi, Yuta"]
issued: 2023
publisher: "Mitsubishi Heavy Industries Technical Review 60(3)"
link: "https://www.mhi.co.jp/technology/review/pdf/e603/e603090.pdf"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Latest Initiative of Intelligent Solution TOMONI® to Achieve Carbon Neutrality

**Provenance.** Original eight-page MHI technical review, read service scope and combustion-tuning sections, pp.1–4, and other application descriptions. Found through searches for TOMONI unit counts and LTSA links. Publisher's current PDF route: https://www.mhi.com/technology/review/sites/g/files/jwhtju2326/files/tr/pdf/e603/e603090.pdf . No DOI shown.

**Who is behind it.** MHI GTCC/ICT and steam-maintenance engineers describe their employer's commercial products and development work; vendor evidence, not an independent operational-security assessment.

## Facts

- TOMONI served "138 thermal power plant units" at end-May 2023, cloud-connected and supporting LTSA maintenance/availability guarantees (p.2 §2). Original vendor count; not a count of remote-tuning installations. ^f1
- The report describes network access allowing an engineer "to remotely change the parameters" for combustion tuning (pp.3–4 §3.1.2). Original engineering description, September 2023. ^f2
- The automatic variant allows the customer to "check and judge on changing of parameters" while MHI engineers support remotely; F-type validation at a commercial plant reached the point where "technical development was completed", while J/JAC/GAC development continued (p.4). Original development-status account, September 2023. ^f3

## Views

- The authors expect reduced travel and tuning delays, while stressing communication latency constraints. No quantified confidence or security validation. ^v1

## Summary

TOMONI combines remote data analysis with specific control applications. This report directly describes remote combustion-parameter changes and separates them from an automatic local system involving customer judgment. It does not say every monitoring customer authorizes remote writing or that the customer step governs every remote session.

## Key numbers

- 138 thermal units at end-May 2023 (f1); broader 2025 reach is a separate record, [[MHI Sustainability Databook 2025 - TOMONI real-time connections]].

## Methods and limits

Mixed commercial/development cases. No fleetwide write privilege matrix, firmware/protection permissions, session approver or common-credential scope. LTSA support is documented; a universal contractual obligation to maintain access is not.
