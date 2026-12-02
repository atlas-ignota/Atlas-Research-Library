---
type: "source"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI cyber risk assessments for critical infrastructure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Mitigating Artificial Intelligence (AI) Risk: Safety and Security Guidelines for Critical Infrastructure Owners and Operators"
author: ["U.S. Department of Homeland Security"]
issued: "2024-04"
publisher: "U.S. Department of Homeland Security"
link: "https://www.dhs.gov/sites/default/files/2024-04/24_0426_dhs_ai-ci-safety-security-guidelines-508c.pdf"
---

# Mitigating Artificial Intelligence (AI) Risk: Safety and Security Guidelines for Critical Infrastructure Owners and Operators

**Provenance.** Read original executive/introduction, risk synthesis, guidelines and Appendix A; relevant Appendix B mappings. Found via DOE/GAO citations. Public cross-sector synthesis of January 2024 submissions, not all underlying assessments. Cover gives April 2024. Full text.

**Who is behind it.** DHS/CISA, consulting Commerce, sector risk managers and regulators; uses NIST AI RMF and existing government policies. Voluntary guidance and reported sector findings, not attack testing.

## Facts
- Synthesis draws on “sector-specific AI risk assessments” completed in January 2024 (p.4). As of April 2024; original government description, underlying reports not independently read here. ^f1
- SRMAs identified “more than 150 beneficial uses of AI” (p.7). Same date; reported use cases, not 150 deployed systems. ^f2
- Attack-using-AI category includes “automate, enhance, plan, or scale physical attacks” and cyber compromises (p.9). Same date; definition of risk, not demonstrated catastrophic capability. ^f3
- Appendix A lists “backup systems (including manual and non-AI systems)” and physical/manual process redundancy (pp.17–20). Same date; original recommendations, not validated survival under attack. ^f4

## Views
- DHS recommends context-specific risk assessment and mitigations across attacks using AI, attacks targeting AI and AI design/implementation failures; its risk inventory is neither exhaustive nor priority-ranked (pp.7–9,16). ^v1
- Maintaining institutional knowledge to operate critical systems without AI, offline backups and continuity exercises should support resilience (pp.20–21). No restoration-time guarantee follows. ^v2

## Summary
This is the accessible primary synthesis closest to the January sector assessments. It identifies generic attack mechanisms, including reconnaissance, automatic parsing, modeling/inference, exploit development, evasion, autonomous malware and machine-speed decisions. It separately covers adversarial manipulation of deployed models and unsafe implementation. These categories describe possible ways AI interacts with infrastructure; they do not establish that any one attack can cause a national catastrophe.

The guidance translates its taxonomy into the NIST Govern/Map/Measure/Manage functions. It asks operators to inventory context-specific exposure, assign accountability, evaluate impacts and controls, and plan response and recovery. Its manual, physical and non-AI alternatives go beyond a generic instruction to supervise a model, but the document does not demonstrate that those alternatives remain available during coordinated cyber compromise.

## Key numbers
- Sixteen critical-infrastructure sectors; over 150 reported beneficial uses grouped into ten categories (pp.4,7). Not catastrophe denominators.
- No attacker budget, capability threshold, event probability, outage footprint or quantitative restoration interval.

## Methods and limits
Sector self-reports and policy synthesis. No single binding attack-chain constraint. Recovery is qualitative; manual operation is not an explicit assumption of software-independent protective hardware. [[AI risk assessment guidance for infrastructure - GAO-25-107435]] audits gaps in the underlying assessment process.
