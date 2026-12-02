---
type: topic
title: "Cybersecurity control effectiveness and insurance evidence"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-20
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Cybersecurity control effectiveness and insurance evidence

**Scope.** What account telemetry, insurer claims, incident-response records, organizational surveys and reviews establish about cybersecurity controls and loss outcomes. Separates predictive risk groups, account compromise, victim-conditional payments, detected product exposure and causal intervention effects. [[Insurance and incentives for grid and industrial cyber resilience]] covers insurance contracts and adoption incentives; [[Ransomware recovery, payment and attack-volume evidence]] covers the recovery/payment endpoint in depth.

**Read this first.** This topic organizes the cited source notes and their reported limits; it does not add a fresh audit of the underlying records. Preserve the edition, jurisdiction, sample and observed endpoint attached to each finding.

## Overview

- **The control-effectiveness literature does not supply one pooled causal effect.** Woods andSeymour compare relative rankings across heterogeneous outcomes and measurement systems, explicitly leaving univariate insurer associations vulnerable to confounding. [Woods 2023 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Evidence-based%20cybersecurity%20policy%20-%20security%20control%20meta-review.md)

- **Strong account-levelMFA evidence has a narrow endpoint.** Microsoft’s estimated 99.22%relative reduction concerns account compromise during its 2022 measurement window, rather than organization-level claims, infrastructure incidents or financial losses. [Meyer 2023 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/How%20effective%20is%20multifactor%20authentication%20at%20deterring%20cyberattacks.md)

- **Risk stratification is different from improving a control.** Gallagher’s 3.17-fold scan-score fifth contrast and 6.93-fold augmented contrast predict claim groups; neither estimates the benefit of installing one product or changing patch cadence. [Pocock 2024 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Scanning%20the%20Horizon%20-%20Gallagher%20Re%202024.md)

- **Successful recovery is distinct from having backups.** Arete/Cyentia associate recovery success with 65%rather than 84%payment likelihood among ransomware victims; this comparison does not estimate attack prevention or total financial-loss reduction. [Arete 2022 f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Mitigating%20Ransomwares%20Impact%20-%20Arete%20and%20Cyentia%202022.md)

- **Zero claims need adopter and time-at-risk denominators.** At-Bay’s zeroAkira claims amongMDRcustomers and survivor-pattern claims lack the relevant public population and insured-time counts. [At-Bay 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/At-Bay%20InsurSec%20Report%202026%20-%20MDR%20evidence%20and%20missing%20denominators.md)

- **Detection and timing can change apparent control associations.** TheUKbreaches survey combines currently self-reported controls with recalled detected/reported incidents over the prior year, complicating direction and comparison. [Department for Science 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cyber%20security%20breaches%20survey%202025-2026%20-%20measurement%20limits.md)

## Facts

### Self-reported controls and unadjusted event ratios do not establish interventions

- DSIT's Pye Tait Cyber Essentials evaluation surveys 606 current/lapsed users and 516 never-certified organizations, with nonrandom user recruitment. Supply-chain incident reductions are respondent perceptions: 8% notice a reduction, 35% do not and 57% cannot say; these are not observed incident-rate effects. [Cyber Essentials 2024 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Cyber%20Essentials%20impact%20evaluation.md)
- ASD's 2025 Commonwealth posture survey records 101 non-corporate and 79 other government-entity responses, with reported 94% participation. Overall Essential Eight Maturity Level 2-or-higher rises from 15% in 2024 to 22% in 2025; the least mature strategy sets the overall score, and self-reported maturity is not causal incident-reduction evidence. [ASD 2025 posture f1-f2, Summary](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/The%20Commonwealth%20Cyber%20Security%20Posture%20in%202025.md)

- Marsh pairs organizational cybersecurity self-reports with November 2020–November 2021 claims and notices of circumstances, including events without insured loss. Undisclosed matched sample and control-level denominators constrain its unadjusted practice/event ratios and prevent interpreting them as causal savings. [Marsh McLennan 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Using%20data%20to%20prioritize%20cybersecurity%20investments.md)

- **Woods et al.** The paper separates security, threat and exposure as latent explanatory factors and compromise from resulting harm (§II). It observes that harm studies often “sample exclusively from compromised entities”, preventing estimation of prevention frequency from that sample alone. Original synthesis, 2021. [SoK: Quantifying Cyber Risk f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/SoK%20-%20Quantifying%20Cyber%20Risk.md)

- **Gandal et al.** The July 2020–March 2021 survey drew 2,500 firms from a 29,825-firm private-sector population with more than ten employees; 2,020 responded (81%). Analysis uses only 993 aware of INCD guidance, rather than the full national sample (§3, manuscript pp. 8–10). Both controls and previous-12-month incidents are self-reported. The incident question includes “both attack attempts and successful breaches” (p. 10), not solely loss-making compromises. Original analysis, 2023. [Empirically evaluating the effect of security precautions on cyber incidents f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Empirically%20evaluating%20security%20precautions%20and%20cyber%20incidents.md)

- **Akamai.** The research surveyed “1,200 security and technology leaders worldwide” in 2025 (methods, p. 22). Exact field dates, recruitment, response rate, questionnaire and weighting are absent. Controls and outcomes are respondent reports; no technical verification or claims matching is described. Original vendor-commissioned survey. [Segmentation Impact Study 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Segmentation%20Impact%20Study%202025%20-%20vendor%20survey%20limits.md)

- **Kemp.** The abstract describes Bayesian model averaging on “5,872 businesses” from the 2018–2021 UK Cyber Security Breaches Survey rounds (Abstract). Original secondary analysis of self-reported government survey data; publication 2023. Detailed coefficients, uncertainty, outcome definitions and per-control Ns remain unread. [Exploring public cybercrime prevention campaigns and victimization of businesses: A Bayesian model averaging approach f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cybercrime%20prevention%20campaigns%20and%20business%20victimization%20-%20Kemp%202023.md)

- **Marsh McLennan Cyber Risk Intelligence Center.** Marsh reports regular tabletop/scenario exercises were associated with being “13% less likely” to experience a material cyber event versus not doing them (press release, study-results paragraph). The landing page describes thousands of organizations, but exact matched N, observation period and outcome definition are not supplied. Original producer announcement of its 2025 study, not independently checked analysis. [Cybersecurity signals: Connecting controls and incident outcomes f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cybersecurity%20signals%20-%20Marsh%202025%20announcement%20and%20access%20limits.md)

### Reviews compare heterogeneous prediction evidence rather than pooled causal effects

- CIS's Community Defense Model maps all safeguards to 383 of 446 ATT&CK techniques with assigned mitigations, or 86%, after excluding 84 of 530 techniques without a mitigation assignment. This developer-produced expert coverage model measures neither prevented incidents nor causal cost-effectiveness. [CIS CDM 2021 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/CIS%20Community%20Defense%20Model%20v2.0.md)

- Woods and Seymour compare relative effect rankings because outcome definitions, models and measurement systems differ across 18 studies. Their review is not a pooled causal meta-analysis; univariate insurer practice associations remain vulnerable to confounding and commercial publication bias. [Woods 2023 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Evidence-based%20cybersecurity%20policy%20-%20security%20control%20meta-review.md)

### Risk-group prediction and control-specific effects are different claims

- Tajalizadehkhoob and colleagues study fifteen indicators across 442,684 domains at 1,259 shared-hosting providers. Their roughly fourfold phishing contrast between provider web-security deciles is an adjusted aggregate association; they explicitly reject interpreting provider-level analysis as individual-domain causation. [Herding Vulnerable Cats 2017 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Herding%20Vulnerable%20Cats%20-%20Provider-Level%20Patching%20Associations.md)

- Gallagher’s worst-versus-best scan-score fifths differ 3.17-fold in claims, rising to 6.93 with additional firm attributes. These are risk-group prediction ratios in an observational insurer sample, not the effect of installing a control, patching a day earlier or reducing incident severity. [Pocock 2024 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Scanning%20the%20Horizon%20-%20Gallagher%20Re%202024.md)

### Account compromise and organization losses have different denominators

- Doerfler and colleagues retrospectively match threat-intelligence credentials with Google logins from February 23–May 31, 2018. On-device prompts block 99% of phishing-rooted and 90% of targeted attacks among served challenges, versus 96% and 76% for SMS; challenge assignment is uncontrolled and the sample is nonrandom. [Login challenges 2019 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Evaluating%20Login%20Challenges%20as%20a%20Defense%20Against%20Account%20Takeover.md)

- Microsoft estimates median compromise rates of 0.0079% with MFA and 1.0071% without, reporting 99.22% relative risk reduction for its 2022 account window. This account-compromise endpoint and estimation procedure do not measure organization-level incident frequency, claims or financial-loss prevention. [Meyer 2023 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/How%20effective%20is%20multifactor%20authentication%20at%20deterring%20cyberattacks.md)

### Victim-conditional recovery comparisons do not measure attack prevention

- Arete/Cyentia find ransomware payment likelihood 65% with successful recovery versus 84% without, and demand fractions paid 38% versus 54%. These selected-victim associations differ from merely possessing backups and estimate neither prevented attacks nor total loss reduction. [Arete 2022 f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Mitigating%20Ransomwares%20Impact%20-%20Arete%20and%20Cyentia%202022.md)

### Detected exposure categories and portfolio baselines shape insurer ratios

- Coalition reports 2.5-times claim likelihood for exposed RDP, about twice for Fortinet and nearly five times for CiscoASA in 2023. Comparisons use its whole policy portfolio, with undisclosed subgroup counts, rather than matched firms lacking each device or device-attributable loss severity. [Coalition 2024 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Coalition%202024%20Cyber%20Claims%20Report%20-%20exposed%20remote%20access.md)

- At-Bay reports Cisco and Citrix SSLVPN users 6.8-times as likely to have a ransomware claim as firms with no VPN detected during January 2024–Q1 2025. Detection categories, undisclosed subgroup denominators and unadjusted legacy-stack differences prevent a causal removal/substitution estimate. [At-Bay 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/At-Bay%202025%20InsurSec%20Rankings%20-%20email%20and%20remote%20access.md)

### Zero claims and survivor patterns need adoption and time-at-risk denominators

- At-Bay says no MDR customer filed an Akira claim in 2025 and that observed unencrypted victims had round-the-clock MDR plusEDR. Undisclosed MDR customer counts/time at risk and selection among victims prevent converting these patterns into an MDR survival or prevention rate. [At-Bay 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/At-Bay%20InsurSec%20Report%202026%20-%20MDR%20evidence%20and%20missing%20denominators.md)

### Detection, reporting and temporal order affect control-outcome comparisons

- The UK2025/2026 breaches survey counts incidents organizations identified and were willing to report, while controls are reported at interview and incidents recalled over the past year. Different detection capacity and uncertain temporal order can distort apparent control/incident associations. [Department for Science 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cyber%20security%20breaches%20survey%202025-2026%20-%20measurement%20limits.md)

### Public incident baselines do not estimate control-specific treatment effects

- Cyentia’s 2024 IRIS ransomware report aggregates over 14,000 publicly recorded events, mainly 2019–2023, from disclosures, litigation, filings and information requests. The dataset supplies exposure/loss baselines conditional on public visibility rather than matched control-adoption effects. [Cyentia Institute 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/IRIS%20Ransomware%202024%20-%20loss%20baselines%20are%20not%20control%20effects.md)

### Red-team notification, exercise constraints and containment

- CISA observed phishing hosts isolated within ten, two and twenty minutes, terminating their command channels. These host-containment endpoints differ from comprehensive cloud cleanup; later compromise followed a deliberately supplied replacement foothold. [A Tale of Two SOCs - CISA AA26-237A f3](../sources/AI%20infrastructure%20security/2026-10-17/A%20Tale%20of%20Two%20SOCs%20-%20CISA%20AA26-237A.md).
- CISA reports defenders removing a notified site but leaving its server running, declaring an incident a week later and cutting access over weeks. Persistence interpretation must retain the exercise's agreed monitoring-only response constraint. [CISA Enhancing Cyber Resilience - AA24-326A f2](../sources/AI%20infrastructure%20security/2026-10-17/CISA%20Enhancing%20Cyber%20Resilience%20-%20AA24-326A.md).
- CISA's 2022 assessment summary reports no detection, while detailed findings more narrowly describe no Phase I deconfliction or confirmation. This does not establish that no individual alert or defensive event occurred. [CISA Red Team Shares Key Findings - AA23-059A f2](../sources/AI%20infrastructure%20security/2026-10-17/CISA%20Red%20Team%20Shares%20Key%20Findings%20-%20AA23-059A.md).
- CISA describes an eight-month SILENTSHIELD assessment with official SOC notification five months in. Notification was distinct from organic discovery; the full exercise is not an eight-month unobserved intrusion interval. [CISA SILENTSHIELD Federal Agency Assessment - AA24-193A f1](../sources/AI%20infrastructure%20security/2026-10-17/CISA%20SILENTSHIELD%20Federal%20Agency%20Assessment%20-%20AA24-193A.md).

- MITRE's Enterprise 2024 methodology separates contextual detection, confirmed procedure blocking, noise and raw alerts, with some setup actions outside scored detection; these product-evaluation categories and denominators do not establish production analyst response times, campaign eradication or incident closure. [MITRE 2024 f1, f2, f3, f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/MITRE%20ATT%26CK%20Evaluations%20-%20Enterprise%202024%20methodology.md).

- Storm and colleagues test five commercial/open intrusion-detection products using five scripted substation attacks across five runs. StationGuard alerts on all tested attacks, but correctly classifies only specified ICS-context cases; detection is a syslog alert, not operator response, containment or field effectiveness. The authors attribute some weaker results to unstable learned baselines and tuning. [Storm et al. 2023 f1–f3, v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Testing%20commercial%20OT%20IDS%20in%20a%20substation%20HIL%20testlab%20-%20Storm%202023.md)

## Views

- Forrester analyst Allie Mellen cautions that historical ATT&CK telemetry coverage, contextual detections and actionable alerts answer different operational needs; she identifies possible noise and manual-work tradeoffs without demonstrating that higher-coverage products have worse production false-positive rates. [Mellen 2022 f1, v1, v2](../sources/AI%20infrastructure%20security/2026-10-17/MITRE%20Coverage%20Is%20Not%20As%20Great%20As%20Your%20Vendor%20Says%20-%20Mellen%202022.md).

- Kenosha CIO Kris Keckler told Wisconsin Public Radio in October 2021 that free security assistance could reach the district faster than its insurer and that some policies restrict unapproved responders. Janesville separately confirmed insurance and insurer contact. These are named district accounts about response access/constraints, without policy inspection, measured response times or demonstrated insurer effects on recovery or losses. [Fox 2021 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Wisconsin%20school%20CIO%20on%20accepting%20CRT%20help%20and%20insurer%20restrictions%20-%20WPR%202021.md)

## Contradictions

- Coalition’s whole-portfolio comparison andAt-Bay’s no-VPN-detected comparison use different baselines. The reported remote-access ratios cannot be pooled as causal product-removal effects. [Coalition 2024 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Coalition%202024%20Cyber%20Claims%20Report%20-%20exposed%20remote%20access.md)

- Publicly disclosed incident aggregates and insurer claim portfolios observe different populations; neither automatically supplies the exposure denominator needed to infer control-specific prevention. [Cyentia Institute 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/IRIS%20Ransomware%202024%20-%20loss%20baselines%20are%20not%20control%20effects.md)

## Key numbers

The values above retain their source-specific dates, populations and cost or outcome definitions; they are not pooled.

## Open questions

No directly matching existing Q-note was located in the shared knowledge folder; the neighboring topics in Scope provide the current routes.

## Gaps

- No reviewed evidence directly estimates a utility-specific causal effect of an independently enforced hardening mandate on physical damage or prolonged outage.

- Many insurers omit policy, claim, product-subgroup and time-at-risk denominators, confidence intervals or adjustment details.

- Prospective control timing, rollout quality, attack exposure, detection and claim/reporting selection need explicit measurement before comparing adopters.

- Organization-level prevention, account compromise, ransom payment, interruption length and total loss require different denominators and cannot be substituted.

- Commercial and vendor selection/publication incentives limit the independence of several claimed product ormanaged-service comparisons.

## Sources

- [2024 Cyber Claims Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Coalition%202024%20Cyber%20Claims%20Report%20-%20exposed%20remote%20access.md) · tier 1 · report · 2024
- [2025 InsurSec Rankings: Email and Remote Access](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/At-Bay%202025%20InsurSec%20Rankings%20-%20email%20and%20remote%20access.md) · tier 1 · report · 2025
- [A Tale of Two SOCs: Insights From Two Red Team Assessments](../sources/AI%20infrastructure%20security/2026-10-17/A%20Tale%20of%20Two%20SOCs%20-%20CISA%20AA26-237A.md) · tier 1 · report · 2026
- [CISA Red Team Shares Key Findings to Improve Monitoring and Hardening of Networks](../sources/AI%20infrastructure%20security/2026-10-17/CISA%20Red%20Team%20Shares%20Key%20Findings%20-%20AA23-059A.md) · tier 1 · report · 2023
- [CISA Red Team’s Operations Against a Federal Civilian Executive Branch Organization Highlights the Necessity of Defense-in-Depth](../sources/AI%20infrastructure%20security/2026-10-17/CISA%20SILENTSHIELD%20Federal%20Agency%20Assessment%20-%20AA24-193A.md) · tier 1 · report · 2024
- [Cybersecurity signals: Connecting controls and incident outcomes](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cybersecurity%20signals%20-%20Marsh%202025%20announcement%20and%20access%20limits.md) · tier 1 · report · 2025
- [Empirically evaluating the effect of security precautions on cyber incidents](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Empirically%20evaluating%20security%20precautions%20and%20cyber%20incidents.md) · tier 1 · paper · 2023
- [Enhancing Cyber Resilience: Insights from CISA Red Team Assessment of a U.S. Critical Infrastructure Sector Organization](../sources/AI%20infrastructure%20security/2026-10-17/CISA%20Enhancing%20Cyber%20Resilience%20-%20AA24-326A.md) · tier 1 · report · 2024
- [Evidence-based cybersecurity policy? A meta-review of security control effectiveness](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Evidence-based%20cybersecurity%20policy%20-%20security%20control%20meta-review.md) · tier 1 · paper · 2023
- [How effective is multifactor authentication at deterring cyberattacks?](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/How%20effective%20is%20multifactor%20authentication%20at%20deterring%20cyberattacks.md) · tier 1 · paper · 2023
- [Mitigating Ransomware’s Impact: Investigative Cybercrime Series, Vol 1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Mitigating%20Ransomwares%20Impact%20-%20Arete%20and%20Cyentia%202022.md) · tier 1 · report · 2022
- [Scanning the Horizon: How broadening our use of cybersecurity data can help insurers](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Scanning%20the%20Horizon%20-%20Gallagher%20Re%202024.md) · tier 1 · report · 2024
- [SoK: Quantifying Cyber Risk](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/SoK%20-%20Quantifying%20Cyber%20Risk.md) · tier 1 · paper · 2021
- [Using data to prioritize cybersecurity investments](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Using%20data%20to%20prioritize%20cybersecurity%20investments.md) · tier 1 · report · 2023
- [Testing Commercial Intrusion Detection Systems for Industrial Control Systems in a Substation Hardware in the Loop Testlab](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Testing%20commercial%20OT%20IDS%20in%20a%20substation%20HIL%20testlab%20-%20Storm%202023.md) · tier 1 · paper · 2023
- [CIS Community Defense Model v2.0](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/CIS%20Community%20Defense%20Model%20v2.0.md) · tier 1 · report · 2021
- [Cyber Essentials impact evaluation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Cyber%20Essentials%20impact%20evaluation.md) · tier 1 · report · 2024
- [Evaluating Login Challenges as a Defense Against Account Takeover](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Evaluating%20Login%20Challenges%20as%20a%20Defense%20Against%20Account%20Takeover.md) · tier 1 · paper · 2019
- [Herding Vulnerable Cats: A Statistical Approach to Disentangle Joint Responsibility for Web Security in Shared Hosting](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Herding%20Vulnerable%20Cats%20-%20Provider-Level%20Patching%20Associations.md) · tier 1 · paper · 2017
- [The Commonwealth Cyber Security Posture in 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/The%20Commonwealth%20Cyber%20Security%20Posture%20in%202025.md) · tier 1 · report · 2026
- [Enterprise 2024](../sources/AI%20infrastructure%20security/2026-10-17/MITRE%20ATT%26CK%20Evaluations%20-%20Enterprise%202024%20methodology.md) · tier 2 · webpage · 2024
- [Cyber security breaches survey 2025/2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cyber%20security%20breaches%20survey%202025-2026%20-%20measurement%20limits.md) · tier 3 · report · 2026
- [Exploring public cybercrime prevention campaigns and victimization of businesses: A Bayesian model averaging approach](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cybercrime%20prevention%20campaigns%20and%20business%20victimization%20-%20Kemp%202023.md) · tier 3 · paper · 2023
- [Information Risk Insights Study: Ransomware — A Detailed Analysis of the Frequency and Impact of Ransomware Events](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/IRIS%20Ransomware%202024%20-%20loss%20baselines%20are%20not%20control%20effects.md) · tier 3 · report · 2024
- [InsurSec Report 2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/At-Bay%20InsurSec%20Report%202026%20-%20MDR%20evidence%20and%20missing%20denominators.md) · tier 3 · report · 2026
- [MITRE ATT&CK Evals: Getting 100% Coverage Is Not As Great As Your Vendor Says It Is](../sources/AI%20infrastructure%20security/2026-10-17/MITRE%20Coverage%20Is%20Not%20As%20Great%20As%20Your%20Vendor%20Says%20-%20Mellen%202022.md) · tier 3 · post · 2022
- [Segmentation Impact Study 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Segmentation%20Impact%20Study%202025%20-%20vendor%20survey%20limits.md) · tier 3 · report · 2025
- [Ransomware, phishing and cyberattacks are increasingly hitting Wisconsin school districts, most recently in Janesville](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Wisconsin%20school%20CIO%20on%20accepting%20CRT%20help%20and%20insurer%20restrictions%20-%20WPR%202021.md) · tier 3 · article · 2021
