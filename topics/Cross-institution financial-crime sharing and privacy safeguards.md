---
type: topic
title: "Cross-institution financial-crime sharing and privacy safeguards"
areas: ["AI infrastructure security"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Cross-institution financial-crime sharing and privacy safeguards

**Scope.** 314(b), COSMIC, collaborative AML prototypes, PETs contests and their legal, privacy, error and production boundaries. These are institutional analogies for AI-security information sharing. [[Near-miss and incident sharing among infrastructure operators]] covers cyber learning; [[Security assessments of confidential AI serving]] covers AI serving assurance.

**Read this first.** This organizes existing library reading notes; their edition, reading and attribution limits apply. This pass does not newly verify the primary publications.

## Overview

- **Legal permission and privacy-preserving computation are distinct.**314(b) permits controlled disclosure; COSMIC provides a governed sharing platform; PETs prototypes make separate technical assumptions. [FinCEN f2–f3](../sources/AI%20infrastructure%20security/2026-10-18/Section%20314b%20Fact%20Sheet%20-%20June%202026.md) [MAS f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/COSMIC%20launch%20-%20MAS%20April%202024.md) [Asif f3](../sources/AI%20infrastructure%20security/2026-10-18/US-UK%20PETs%20Prize%20-%20Privacy-Enhanced%20Federated%20Anomaly%20Detection.md)
- **Operational activity is reported but not a confirmed-crime rate.** COSMIC's first-year STR/account counts lack public false-match/case-validation denominators. [FATF/APG f1–f2](../sources/AI%20infrastructure%20security/2026-10-18/Mutual%20Evaluation%20of%20Singapore%20-%20COSMIC%20first-year%20outcomes.md)
- **Synthetic utility does not establish production readiness.** Aurora's results concern synthetic networks, and FCA describes post-sprint access/procurement barriers. [Aurora f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/Project%20Aurora%20-%20Cross-institution%20AML%20PETs%20proof%20of%20concept.md) [FCA f2–f3](../sources/AI%20infrastructure%20security/2026-10-18/FCA%20TechSprint%20Approach%20-%20Data%20and%20post-event%20limits.md)

## Facts

### Legal permission, launch and reported operational activity

- FinCEN's 2022 account reports over 7,000 participating institutions at year-end 2020 and 17,384 SAR narratives referencing 314(b). Mentions are not confirmed crimes or unique customers, and its chart/prose labels differ on a growth measure. [FinCEN participation f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/314b%20Participation%20and%20Reporting%20-%20FinCEN%202022.md)
- FinCEN's June 2026 fact sheet retains voluntary participation and permits controlled personal-information sharing within safe-harbour conditions. It is not a raw-data-locality requirement. [FinCEN fact sheet f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/Section%20314b%20Fact%20Sheet%20-%20June%202026.md)
- MAS launched COSMIC on April 1, 2024 when its law/regulations also commenced. Six named co-developing banks participated voluntarily in the first phase. [MAS launch f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/COSMIC%20launch%20-%20MAS%20April%202024.md)
- Tan's parliamentary explanation distinguishes Request/Provide/Alert modes with increasing thresholds and requires independent relationship decisions rather than sole reliance on shared information. [COSMIC speech f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/COSMIC%20legal%20safeguards%20-%20Alvin%20Tan%20May%202023.md)
- FATF/APG's 2026 evaluation repeats first-year COSMIC results of 461 additional STRs, SGD1.6bn concerned and 1,152 account closures, plus two directly detected networks. These are operational reports/closures, without public case validation or false-match denominators. [Singapore evaluation f1–f2](../sources/AI%20infrastructure%20security/2026-10-18/Mutual%20Evaluation%20of%20Singapore%20-%20COSMIC%20first-year%20outcomes.md)

### Experiments, technical tradeoffs and production transition

- FCA's 2019 TechSprint had over 140 active participants and ten teams demonstrating approaches. Its synthetic demonstrations report no event-wide precision/recall, filed-SAR or confirmed-crime total. [TechSprint 2019 f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/Global%20AML%20and%20Financial%20Crime%20TechSprint%202019.md)
- FCA's 2020 review says it supplied synthetic data and identifies staffing, validation, bank partnerships, procurement and temporary data/cloud access as barriers after PoCs. It does not say every prototype failed. [FCA approach f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/FCA%20TechSprint%20Approach%20-%20Data%20and%20post-event%20limits.md)
- BIS Aurora uses synthetic entities/institutions; full-transaction FHE was infeasible in its setup. Reported relative detection/false-positive improvements compare synthetic planted networks with a siloed-rule baseline, not live false-match rates. [Aurora f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/Project%20Aurora%20-%20Cross-institution%20AML%20PETs%20proof%20of%20concept.md)
- The PETs contest's anomaly task uses synthetic Swift data and a privacy-red-team phase; NIST hosts a bank-flag inference claim without team identities or numeric denominators. Federation alone does not establish privacy. [NIST challenge f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/US-UK%20PETs%20Prize%20Challenge%20-%20NIST%20programme%20and%20red-team%20record.md)
- Asif and colleagues' challenge solution evaluates roughly 3m synthetic transactions/1% anomalies and reports AP improving 0.91→0.97 with bank features. AP is not a97% operating-point precision or 3% false-match rate; semi-honest/no-collusion assumptions qualify its security. [Asif et al. f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/US-UK%20PETs%20Prize%20-%20Privacy-Enhanced%20Federated%20Anomaly%20Detection.md)

## Views

## Contradictions

## Key numbers

Numbers remain attached to their dated source and population above.

## Open questions

No dedicated existing Q-note was identified in this organizing pass.

## Gaps

No common independent false-match rate, confirmed-crime outcome or causal deployment evaluation is supplied. Distinguish permissive data sharing, encryption, federation, privacy leakage and legal compliance.

## Sources
- [Information Sharing Insights: 314(b) Participation and Reporting](../sources/AI%20infrastructure%20security/2026-10-18/314b%20Participation%20and%20Reporting%20-%20FinCEN%202022.md) · tier 1 · report · 2022
- [Project Aurora: The power of data, technology and collaboration to combat money laundering across institutions and borders](../sources/AI%20infrastructure%20security/2026-10-18/Project%20Aurora%20-%20Cross-institution%20AML%20PETs%20proof%20of%20concept.md) · tier 1 · report · 2023
- [Section 314(b) Fact Sheet](../sources/AI%20infrastructure%20security/2026-10-18/Section%20314b%20Fact%20Sheet%20-%20June%202026.md) · tier 1 · report · 2026
- [U.S.-U.K. PETs Prize Challenge: Anomaly Detection via Privacy-Enhanced Federated Learning](../sources/AI%20infrastructure%20security/2026-10-18/US-UK%20PETs%20Prize%20-%20Privacy-Enhanced%20Federated%20Anomaly%20Detection.md) · tier 1 · paper · 2024
- [MAS Launches COSMIC Platform to Strengthen the Financial System’s Defence Against Money Laundering and Terrorism Financing](../sources/AI%20infrastructure%20security/2026-10-18/COSMIC%20launch%20-%20MAS%20April%202024.md) · tier 2 · article · 2024
- [Financial Services and Markets (Amendment) Bill — Second Reading Speech, 9 May 2023](../sources/AI%20infrastructure%20security/2026-10-18/COSMIC%20legal%20safeguards%20-%20Alvin%20Tan%20May%202023.md) · tier 2 · testimony · 2023
- [Fostering innovation through collaboration: The evolution of the FCA TechSprint Approach](../sources/AI%20infrastructure%20security/2026-10-18/FCA%20TechSprint%20Approach%20-%20Data%20and%20post-event%20limits.md) · tier 2 · report · 2020
- [Global AML and Financial Crime TechSprint 2019](../sources/AI%20infrastructure%20security/2026-10-18/Global%20AML%20and%20Financial%20Crime%20TechSprint%202019.md) · tier 2 · webpage · 2019
- [Mutual Evaluation of Singapore: Anti-money laundering and countering the financing of terrorism and proliferation financing measures](../sources/AI%20infrastructure%20security/2026-10-18/Mutual%20Evaluation%20of%20Singapore%20-%20COSMIC%20first-year%20outcomes.md) · tier 2 · report · 2026
- [US-UK PETs Prize Challenge](../sources/AI%20infrastructure%20security/2026-10-18/US-UK%20PETs%20Prize%20Challenge%20-%20NIST%20programme%20and%20red-team%20record.md) · tier 2 · webpage · 2023
