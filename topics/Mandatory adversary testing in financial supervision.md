---
type: topic
title: "Mandatory adversary testing in financial supervision"
areas: ["AI security and control"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Mandatory adversary testing in financial supervision

**Scope.** CBEST, TIBER, DORA TLPT and HKMA assessment requirements, assistance, assessor rules, rollout and published findings. Neighbours: [[Third-party evaluation and audit of frontier AI]], [[Financial trading controls, override and independent verification]] and [[Incident-response exercises and verified corrective action]].

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **The CBEST guide as updated August 25, 2026 requires testing on live production systems under legal and ethical restraints and records regulator-agreed assistance when time constrains attack paths; a leg up is not unassisted attacker success.** [CBEST Implementation Guide f3](../sources/AI%20security%20and%20control/2026-10-17/CBEST%20Implementation%20Guide%20-%202024%20edition%20updated%20August%202026.md)

- **The 2024 CBEST thematic reports insufficient containment even after detection; qualitative red-team findings separate seeing an intrusion from stopping it and supply no prevalence estimate.** [2024 CBEST thematic f2](../sources/AI%20security%20and%20control/2026-10-17/2024%20CBEST%20thematic.md)

- **The Bank of England reported 31 of 34 firms had completed CBEST tests by June 2017, covering banks responsible for over 80% of PRA-regulated lending to the UK real economy; this measures programme coverage.** [Financial Stability Report, June 2017, Issue No. 41 f1](../sources/AI%20security%20and%20control/2026-10-17/Financial%20Stability%20Report%20June%202017%20-%20First%20CBEST%20cycle.md)

- **HKMA’s June 2026 circular planned a response-and-recovery CRTF pilot at selected institutions for late 2026; the announcement is not a completed test or published outcome.** [Strengthening Cyber Resilience amid Artificial Intelligence-Empowered Cyber Threats f2](../sources/AI%20security%20and%20control/2026-10-17/HKMA%20AI-empowered%20cyber%20threats%20-%20Planned%20CRTF%20pilot%202026.md)

## Facts

### Published test findings and outcome denominators

- The Bank of England's September 2021 CBEST letter reports over 400 findings across 20 firms; findings are not independent engagements, successful attacks or verified remediation completions. [2021 CBEST thematic findings f1](../sources/AI%20security%20and%20control/2026-10-17/2021%20CBEST%20thematic%20findings%20-%20Supervisory%20letter.md)

- The 2023 CBEST thematic describes successful threat eradication and rapid response before important-service impacts in some tests; it provides examples without frequencies or a defensive-success denominator. [2023 CBEST thematic f1](../sources/AI%20security%20and%20control/2026-10-17/2023%20CBEST%20thematic.md)

- The cycle-labelled 2025 CBEST thematic aggregates 13 assessments in 2025; this test count and self-rated maturity measures do not estimate successful intrusion or detection rates. [2025 CBEST thematic f1](../sources/AI%20security%20and%20control/2026-10-17/2025%20CBEST%20thematic.md)

- DNB's Steven Maijoor reports that ethical hackers accessed critical system components in many TIBER tests. His February 2023 speech supplies neither a numerator nor a complete success denominator for that outcome; observed access should remain distinct from independently verified subsequent corrective work [Maijoor 2023 f2](../sources/AI%20security%20and%20control/2026-10-17/The%20human%20life%20of%20cyber%20resilience%20-%20Maijoor%202023.md).
- Bundesbank's Balz and Sinn report that some TIBER-DE controls were insufficiently calibrated and that physical-entry and network-device routes bypassed technical protections. Their March 2023 retrospective provides qualitative test findings, rather than a prevalence estimate or independently verified completion rate for corrective measures [Balz and Sinn 2023 f4](../sources/AI%20security%20and%20control/2026-10-17/TIBER-DE%20-%20Three%20years%20of%20testing%20and%20lessons%202023.md).

### Detection, containment and response-channel weaknesses

- The 2024 CBEST thematic reports insufficient containment even after detection; qualitative red-team findings separate seeing an intrusion from stopping it and supply no prevalence estimate. [2024 CBEST thematic f2](../sources/AI%20security%20and%20control/2026-10-17/2024%20CBEST%20thematic.md)

### Production testing, regulator oversight and assistance

- The CBEST guide as updated August 25, 2026 requires testing on live production systems under legal and ethical restraints and records regulator-agreed assistance when time constrains attack paths; a leg up is not unassisted attacker success. [CBEST Implementation Guide f3](../sources/AI%20security%20and%20control/2026-10-17/CBEST%20Implementation%20Guide%20-%202024%20edition%20updated%20August%202026.md)

- Hielkema and Kleijmeer describe Dutch TIBER tests giving attackers assistance when perimeter progress was slow, so later-stage detection and response could still be tested. Their 2019 participant account explains a design choice, rather than measuring unaided penetration rates or completed remediation. [Hielkema and Kleijmeer 2019 f3](../sources/AI%20security%20and%20control/2026-10-17/Lessons%20Learned%20and%20Evolving%20Practices%20of%20TIBER%20in%20the%20Netherlands%202019.md).

### Controlled access to critical functions is not an actual destructive incident

- DNB's Autumn 2020 report says controlled TIBER attacks could in some cases have caused vital-function failures, confidential-information loss or market manipulation; these are regulator inferences from tests, not actual destructive incidents or a quantified capture rate. [Financial Stability Report, Autumn 2020 f2](../sources/AI%20security%20and%20control/2026-10-17/DNB%20Financial%20Stability%20Report%20Autumn%202020%20-%20TIBER%20outcomes.md)

### Testing standards require defensive evidence and remedial ownership

- The final 2025 DORA TLPT standards require reports to distinguish flags reached and not reached, assistance, attack paths and blue-team detections and logs; these are reporting requirements rather than published test outcomes. [Commission Delegated Regulation (EU) 2025/1190 of 13 February 2025 supplementing Regulation (EU) 2022/2554 of the European Parliament and of the Council with regard to regulatory technical standards specifying the criteria used for identifying financial entities required to perform threat-led penetration testing, the requirements and standards governing the use of internal testers, the requirements in relation to the scope, testing methodology and approach for each phase of the testing, results, closure and remediation stages and the type of supervisory and other relevant cooperation needed for the implementation of TLPT and for the facilitation of mutual recognition f4](../sources/AI%20security%20and%20control/2026-10-17/DORA%20TLPT%20technical%20standards%20-%20Regulation%202025-1190.md)

- ECB's 2018 TIBER framework includes follow-up testing in remediation planning and recommends supervisory implementation work. The 2025 edition makes follow-up discretionary and describes tests as snapshots rather than comprehensive assessments; neither edition supplies statistics establishing completed fixes across tested institutions [ECB 2018 f4](../sources/AI%20security%20and%20control/2026-10-17/TIBER-EU%20framework%20-%202018%20and%202025%20editions.md).

### Rollout, remediation and outcome evidence

- The Bank of England reported 31 of 34 firms had completed CBEST tests by June 2017, covering banks responsible for over 80% of PRA-regulated lending to the UK real economy; this measures programme coverage. [Financial Stability Report, June 2017, Issue No. 41 f1](../sources/AI%20security%20and%20control/2026-10-17/Financial%20Stability%20Report%20June%202017%20-%20First%20CBEST%20cycle.md)

- HKMA’s June 2026 circular planned a response-and-recovery CRTF pilot at selected institutions for late 2026; the announcement is not a completed test or published outcome. [Strengthening Cyber Resilience amid Artificial Intelligence-Empowered Cyber Threats f2](../sources/AI%20security%20and%20control/2026-10-17/HKMA%20AI-empowered%20cyber%20threats%20-%20Planned%20CRTF%20pilot%202026.md)

- HKMA’s 2018 annual report says 30 institutions completed assessment stages, including iCAST where appropriate; that does not establish 30 completed adversary simulations. [Annual Report 2018: Banking Stability f1](../sources/AI%20security%20and%20control/2026-10-17/HKMA%20Annual%20Report%202018%20-%20C-RAF%20completion%20and%20iCAST%20denominator.md)

### Assessor requirements and test coverage

- HKMA’s June 2018 circular permits acceptance of professionals lacking listed qualifications after documented expertise and experience assessment; this is a qualification exception, not evidence of assessor performance. [Implementation of Cyber Resilience Assessment Framework f2](../sources/AI%20security%20and%20control/2026-10-17/Hong%20Kong%20C-RAF%20implementation%20-%20Rollout%20and%20remediation%202018.md)

- HKMA’s 2016 C-RAF prefers production for required iCAST but permits production-like environments; maturity tier and environment must be retained when comparing test coverage. [Cyber Resilience Assessment Framework (C-RAF) f1](../sources/AI%20security%20and%20control/2026-10-17/Hong%20Kong%20Cyber%20Resilience%20Assessment%20Framework%20-%20December%202016.md)

- HKMA’s CFI 2.0 announcement applies iCAST to medium/high inherent risk and allocates cohorts individually; the announced scope does not measure completed exercises. [Cybersecurity Fortification Initiative 2.0 f2](../sources/AI%20security%20and%20control/2026-10-17/Hong%20Kong%20Cybersecurity%20Fortification%20Initiative%202.0%20-%202020%20circular.md)

- HKMA’s November 2024 guideline requires regular cyber assessments but gives no numerical interval in the cited public provision; testing mandates and known test frequency remain distinct. [TM-C-1: Supervisory Approach on Cyber Risk Management f2](../sources/AI%20security%20and%20control/2026-10-17/Hong%20Kong%20TM-C-1%20-%20Cyber%20risk%20supervisory%20approach%202024.md)

## Views

## Contradictions

## Key numbers

## Open questions

## Gaps

Mandated coverage and qualitative findings do not supply a common attacker-success rate. Public closure, independent retest, resources and real-incident effects remain incomplete.

## Sources

- [2024 CBEST thematic](../sources/AI%20security%20and%20control/2026-10-17/2024%20CBEST%20thematic.md) · tier 1 · report · 2024
- [2025 CBEST thematic](../sources/AI%20security%20and%20control/2026-10-17/2025%20CBEST%20thematic.md) · tier 1 · report · undated
- [CBEST Implementation Guide](../sources/AI%20security%20and%20control/2026-10-17/CBEST%20Implementation%20Guide%20-%202024%20edition%20updated%20August%202026.md) · tier 1 · report · 2024
- [Commission Delegated Regulation (EU) 2025/1190 of 13 February 2025 supplementing Regulation (EU) 2022/2554 of the European Parliament and of the Council with regard to regulatory technical standards specifying the criteria used for identifying financial entities required to perform threat-led penetration testing, the requirements and standards governing the use of internal testers, the requirements in relation to the scope, testing methodology and approach for each phase of the testing, results, closure and remediation stages and the type of supervisory and other relevant cooperation needed for the implementation of TLPT and for the facilitation of mutual recognition](../sources/AI%20security%20and%20control/2026-10-17/DORA%20TLPT%20technical%20standards%20-%20Regulation%202025-1190.md) · tier 1 · legislation · 2025
- [Financial Stability Report, Autumn 2020](../sources/AI%20security%20and%20control/2026-10-17/DNB%20Financial%20Stability%20Report%20Autumn%202020%20-%20TIBER%20outcomes.md) · tier 1 · report · 2020
- [TIBER-EU Framework: How to implement the European framework for Threat Intelligence-Based Ethical Red Teaming](../sources/AI%20security%20and%20control/2026-10-17/TIBER-EU%20framework%20-%202018%20and%202025%20editions.md) · tier 1 · report · 2018
- [2021 CBEST thematic findings](../sources/AI%20security%20and%20control/2026-10-17/2021%20CBEST%20thematic%20findings%20-%20Supervisory%20letter.md) · tier 2 · report · 2021
- [2023 CBEST thematic](../sources/AI%20security%20and%20control/2026-10-17/2023%20CBEST%20thematic.md) · tier 2 · report · 2023
- [Cyber Resilience Assessment Framework (C-RAF)](../sources/AI%20security%20and%20control/2026-10-17/Hong%20Kong%20Cyber%20Resilience%20Assessment%20Framework%20-%20December%202016.md) · tier 2 · report · 2016
- [Cybersecurity Fortification Initiative 2.0](../sources/AI%20security%20and%20control/2026-10-17/Hong%20Kong%20Cybersecurity%20Fortification%20Initiative%202.0%20-%202020%20circular.md) · tier 2 · report · 2020
- [Financial Stability Report, June 2017, Issue No. 41](../sources/AI%20security%20and%20control/2026-10-17/Financial%20Stability%20Report%20June%202017%20-%20First%20CBEST%20cycle.md) · tier 2 · report · 2017
- [Lessons Learned and Evolving Practices of the TIBER Framework for Resilience Testing in the Netherlands](../sources/AI%20security%20and%20control/2026-10-17/Lessons%20Learned%20and%20Evolving%20Practices%20of%20TIBER%20in%20the%20Netherlands%202019.md) · tier 2 · paper · 2019
- [The human life of cyber resilience](../sources/AI%20security%20and%20control/2026-10-17/The%20human%20life%20of%20cyber%20resilience%20-%20Maijoor%202023.md) · tier 2 · post · 2023
- [TIBER-DE: Eine Erfolgsgeschichte zum Schutz kritischer Infrastrukturen im Finanzsektor](../sources/AI%20security%20and%20control/2026-10-17/TIBER-DE%20-%20Three%20years%20of%20testing%20and%20lessons%202023.md) · tier 2 · article · 2023
- [TM-C-1: Supervisory Approach on Cyber Risk Management](../sources/AI%20security%20and%20control/2026-10-17/Hong%20Kong%20TM-C-1%20-%20Cyber%20risk%20supervisory%20approach%202024.md) · tier 2 · standard · 2024
- [Annual Report 2018: Banking Stability](../sources/AI%20security%20and%20control/2026-10-17/HKMA%20Annual%20Report%202018%20-%20C-RAF%20completion%20and%20iCAST%20denominator.md) · tier 3 · report · 2018
- [Implementation of Cyber Resilience Assessment Framework](../sources/AI%20security%20and%20control/2026-10-17/Hong%20Kong%20C-RAF%20implementation%20-%20Rollout%20and%20remediation%202018.md) · tier 3 · report · 2018
- [Strengthening Cyber Resilience amid Artificial Intelligence-Empowered Cyber Threats](../sources/AI%20security%20and%20control/2026-10-17/HKMA%20AI-empowered%20cyber%20threats%20-%20Planned%20CRTF%20pilot%202026.md) · tier 3 · report · 2026
