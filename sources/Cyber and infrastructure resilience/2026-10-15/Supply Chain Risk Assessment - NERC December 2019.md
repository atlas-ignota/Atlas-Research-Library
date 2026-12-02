---
type: source
kind: report
title: "Supply Chain Risk Assessment: Analysis of Data Collected under the NERC Rules of Procedure Section 1600 Data Request"
author: ["North American Electric Reliability Corporation"]
issued: 2019-12-09
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/compliance/supply-chain-risk-mitigation-program/resource-documents/supply-chain-risk-assesment-report.pdf"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power equipment security and supply-chain mandates"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Supply Chain Risk Assessment

**Provenance.** Official December 9, 2019 report, retrieved from NERC's prod host after finding it through LICRT and FERC's 2023 approval order. Read the survey questions, methods, results and conclusions. Other versions include the same report attached as Exhibit E-2 to the CIP-003-9 petition.

**Who is behind it.** NERC staff, assisted by its CIPC Supply Chain Working Group and Florida Municipal Power Agency's Carter Manucy. A mandatory U.S. compliance-population survey with voluntary Canadian participation; authoritative historical collection, but self-reported practices and public aggregates rather than independent security testing.

## Facts

- NERC received “responses from 1,040 entities”; 654 (63%) reported only low-impact locations, and 386 (37%) a combination of impact categories (p.5). Data collected August 19–November 3, 2019 (p.viii); original survey, not current entity counts. ^f1
- “Approximately 87% of all locations” had low-impact BES Cyber Systems (p.7, Figure 2.1). These are reported locations across the survey's asset classes, not 87% of generation capacity, transmission capability or individual cyber devices. As of the 2019 survey; original result. ^f2
- Among low-only entities' locations, “two-thirds” had external connectivity (p.7). The survey's connectivity concept includes inbound/outbound electronic access and differs from the separately defined External Routable Connectivity used for high/medium systems (p.viii n.6). As of 2019; original survey definition/result. ^f3
- “More than 50%” of low-impact generation locations allowed third-party electronic access (p.vi; discussion p.12). This is a location proportion, not an attacker-controlled MW total. As of 2019; original survey. ^f4
- “Some have taken the position” that absent mandatory low-impact supply-chain requirements they would implement no such mitigation plan (p.5). Other respondents applied enterprise plans; NERC found the hoped-for automatic extension of high/medium procurement protections inconsistent (pp.5,12). As of 2019; original qualitative responses. ^f5

## Views

- NERC staff recommends extending supply-chain standards to lows with remote electronic access. Its rationale is that common vulnerabilities or vendor access can combine individually local failures into an interconnection-wide event (pp.v–vi,12); no probability or specific loss-of-load estimate. ^v1
- Staff identifies third-party access to low-impact generation as particularly concerning and suggests limiting or eliminating access as one mitigation (p.12). This is a security judgment, not evidence that every allowed connection was insecure. ^v2

## Summary

The report is the primary basis for widely repeated claims about the prevalence of low-impact sites and third-party access. It establishes a large lightly regulated population, but its percentages need their original denominators.

Most surveyed locations were low impact, while most low-impact locations were owned by entities that also had higher-impact systems. A small entity count therefore does not capture site exposure. The report also separates generation from transmission: many low-impact generation sites permitted third-party access even inside mixed-impact organizations, while mixed-impact organizations generally disallowed such access at transmission sites.

Two further figures are easily misread. Locations of low-only entities accounted for 3% of all reported low-impact transmission locations (p.10) and 23% of all reported low-impact generation locations (p.11). These figures describe ownership cohorts; they are not the third-party access percentages, and they do not describe the share of the entire transmission or generation system.

The survey did not require a discrete inventory of all low-impact devices; approximate site counts were acceptable, with special instructions for segmented generation to avoid double counting (pp.3–4). Public graphs do not establish nationwide MW or MVA shares, a list of common vendors, or the MW reachable through a common remote service. It is strong evidence for a mapping and governance problem, not a quantified modern attack capability.

## Key numbers

- 1,040 respondents; 654 low-only / 386 mixed; 87% low-impact locations: f1–f2.
- Two-thirds external connectivity in the low-only cohort; over 50% third-party access at low-impact generation locations: f3–f4.
- 3% transmission and 23% generation low-site ownership cohorts (pp.10–11), **not** access rates or capacity shares.

## Methods and limits

Mandatory Section 1600 survey; U.S. response mandatory, Canadian participation encouraged. Approximate location counts, heterogeneous grouping and self-reported plans. The current security posture cannot be inferred from 2019 answers, especially after CIP-003-9 became enforceable in 2026.
