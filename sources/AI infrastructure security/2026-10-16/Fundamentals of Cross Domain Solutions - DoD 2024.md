---
type: "source"
kind: "report"
title: "Fundamentals of Cross Domain Solutions (CDS): US Department of Defense Perspective"
author: ["Adam, Burhan"]
issued: "2024-10"
publisher: "Office of the Under Secretary of Defense for Research and Engineering; NDIA Systems and Mission Engineering Conference"
link: "https://ndia.dtic.mil/wp-content/uploads/2024/systems/O-D_De_Silva.pdf"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fundamentals of Cross Domain Solutions (CDS): US Department of Defense Perspective

**Provenance.** Official DoD conference briefing, followed from an AI-boundary vendor's citation to its original. Full extracted slide text read. An INCOSE search mirror was inaccessible; this NDIA original was retrieved.

**Who is behind it.** Burhan Adam is identified as Director of Systems Security Policy, Standards, and Guidance within OUSD(R&E). Government explanation of its process, not an independent audit of effectiveness.

## Facts

- RTB requirements are "updated annually" (slide 8). Original DoD description as of October 2024; not a claim that the latest 2026 edition was read. ^f1
- Slide 7 identifies the RTB 2021 Baseline Release v4.1 dated 11 July 2022, document NCDSMO-R-00008-004_01, and separate assessment and one-way-tap documents; their full texts were not accessed. The NIPRnet portal is "CAC/PIV required" (slide 16). Original document map, October 2024. ^f2
- Acquisition includes selection followed by "Installation and accreditation testing" (slide 14), then monitoring and maintenance. Original procedural account, October 2024. ^f3

## Views

- DoD urges early contact with the agency CDSO/E and NCDSMO, requirements analysis and a buy/modify/build determination (slide 14). Its reasoning is matching an explicit information-sharing policy and risk assumptions to the chosen implementation (slide 15); no quantitative confidence supplied. ^v1

## Summary

This public briefing is a compact map of documents often described only through vendor explanations. It names the RTB requirements, CDS assessment process, one-way-tap requirements and development/test-environment security requirements as separate instruments. It describes RTB as applying to US government CDSs and foreign military sales, with revisions responding to new threats and vulnerabilities. The portal access condition explains why the full requirements and product inventory could not be independently inspected here.

The briefing also distinguishes access, transfer and multilevel-storage products. Access systems carry keyboard/mouse information toward a lower domain and display information back; transfer systems admit one-way or bidirectional flows and filter content. Those different functions should not inherit each other's claimed guarantees. Enterprise, point-to-point and tactical deployments bring different integration conditions, including constrained power/communications and anti-tamper requirements for tactical systems.

It is a process and architecture orientation, not a certification report. It contains no public exploit findings, certification invoice, measured bypass probability or proof that an AI datacenter implementation meets RTB.

## Key numbers

RTB v4.1 dated 11 July 2022 (slide 7); October 2024 briefing. Numbers identify editions, not elapsed certification time.

## Methods and limits

Explanatory slides; underlying requirements are referenced but not reproduced. No empirical validation.
