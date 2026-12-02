---
type: topic
title: "Machine-identity abuse detection and cloud monitoring"
areas: ["AI infrastructure security"]
updated: 2026-11-05
written-by: "gpt-6 (Codex; serving variant not exposed)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Machine-identity abuse detection and cloud monitoring

**Scope.** Detection of legitimate-credential abuse by service accounts, workload identities and AI agents: documented discovery, labelled evaluations, provider coverage, synthetic checks and timing endpoints. [[Monitoring and intervention for internal AI agents]] covers developer operations; [[Credential revocation and session survival]] covers withdrawing authority.

**Read this first.** This note organizes library source records. Their reading, edition, attribution and verification limits apply; the organizer did not reopen primary publications or reproduce experiments.

## Overview

- **Microsoft’s workload-identity protection documentation explicitly excludes Managed Identities, despite covering several application and service-principal types.** [Securing workload identities f1](../sources/AI%20infrastructure%20security/2026-10-16/Entra%20workload%20identity%20protection%20-%20detection%20scope%20and%20unmeasured%20performance.md)

- **MOLE labels completed harm only after execution is verified in service state. Human reviewers agree on 524/538 sampled classifications, a validation sample containing no refusals; this is a benchmark, not production coverage.** [MOLE: Detecting Insider Threats in AI Agents f2](../sources/AI%20infrastructure%20security/2026-10-16/MOLE%20-%20detecting%20misuse%20by%20AI%20agents%20with%20valid%20credentials.md)

- **Google describes Event Threat Detection latency as generally under 15 minutes from log creation to finding availability, rather than from malicious action to discovery.** [When to expect findings in Security Command Center f1](../sources/AI%20infrastructure%20security/2026-10-16/Google%20Security%20Command%20Center%20-%20detection%20latency%20boundaries.md)

- **StepSecurity attributes discovery of the tj-actions compromise to an unexpected outbound endpoint during CI execution; this is a downstream runtime anomaly, rather than documented detection of the earlier bot-token tag overwrite.** [Harden-Runner detection: tj-actions/changed-files action is comprom… f1](../sources/AI%20infrastructure%20security/2026-10-16/tj-actions%20Harden-Runner%20detection%20-%20runtime%20anomaly%20after%20bot-token%20abuse.md)

- **Fortinet distinguishes IAM credential detection from separate Bedrock credential and new-user checks.** Explicit enablement and credential-type coverage remain necessary to interpret advertised protection. [Fortinet f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Someone%20Else%20Is%20Using%20Your%20AI.md)

## Facts

### Observed discovery and retrospective investigation

- AT&T’s July 2024 filing dates awareness to an attacker’s April 19 claim of stolen call logs; it does not credit a machine-identity detector. [AT&T Inc. Form 8-K — Item 1.05 Material Cybersecurity Incidents (Ju… f1](../sources/AI%20infrastructure%20security/2026-10-16/AT%26T%20Snowflake%20disclosure%20-%20attacker%20claim%20rather%20than%20monitoring%20discovery.md)

- GitHub reports identifying unauthorized npm-production access with a compromised AWS key on April 12, 2022, without publishing the initial alert mechanism or first abusive AWS use. [Security alert: Attack campaign involving stolen OAuth user tokens … f1](../sources/AI%20infrastructure%20security/2026-10-16/GitHub%20stolen%20OAuth%20tokens%20-%20AWS-key%20detection%20and%20retrospective%20campaign%20discovery.md)

- Reviewdog’s maintainer says a compromised PAT overwrote a tag by git push and explains that ordinary tag pushes were absent from public activity; GitHub-held reflog and audit records supplied additional evidence. [\[Security Advisory\] Supply Chain Attack on reviewdog GitHub Actions… f3](../sources/AI%20infrastructure%20security/2026-10-16/reviewdog%20token%20abuse%20-%20external%20discovery%20and%20unavailable%20public%20tag%20logs.md)

- StepSecurity attributes discovery of the tj-actions compromise to an unexpected outbound endpoint during CI execution; this is a downstream runtime anomaly, rather than documented detection of the earlier bot-token tag overwrite. [Harden-Runner detection: tj-actions/changed-files action is comprom… f1](../sources/AI%20infrastructure%20security/2026-10-16/tj-actions%20Harden-Runner%20detection%20-%20runtime%20anomaly%20after%20bot-token%20abuse.md)

### Labelled agent evaluations

- MOLE labels completed harm only after execution is verified in service state. Human reviewers agree on 524/538 sampled classifications, a validation sample containing no refusals; this is a benchmark, not production coverage. [MOLE: Detecting Insider Threats in AI Agents f2](../sources/AI%20infrastructure%20security/2026-10-16/MOLE%20-%20detecting%20misuse%20by%20AI%20agents%20with%20valid%20credentials.md)

- Cracea’s local Azure-log test changes autoencoder recall/FPR from 0.9586/0.7216 to 0.9117/0.0349 when legitimate automation-account traffic is removed. It does not separately evaluate malicious service-account use. [Security Analysis of Azure Active Directory Logs using Machine Lear… f3](../sources/AI%20infrastructure%20security/2026-10-16/Azure%20AD%20log%20anomaly%20detection%20-%20service-account%20filtering%20and%20OAuth%20consent%20tests.md)

- The cloud-workload thesis’s configured Azure tenant detects 1/12 executed Atomic Red Team microattacks in its initial phase. The small human-insider test includes token acquisition but does not establish downstream agent-misuse detection or false-alarm rates. [Investigation of Cloud Workload Security: Development and Evaluatio… f2](../sources/AI%20infrastructure%20security/2026-10-16/Azure%20workload%20micro-attacks%20-%20controlled%20detection%20test%20and%20credential-theft%20limits.md)

### Provider scope and blind spots

- Fortinet describes an AdministratorAccess IAM key used to create an identity, subscribe to models and incur inference charges. Its credential rule excludes Bedrock service-specific credentials, which have a separate creation/reset rule; new-user and posture checks require explicit enablement. [Fortinet f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Someone%20Else%20Is%20Using%20Your%20AI.md)

- Microsoft’s workload-identity protection documentation explicitly excludes Managed Identities, despite covering several application and service-principal types. [Securing workload identities f1](../sources/AI%20infrastructure%20security/2026-10-16/Entra%20workload%20identity%20protection%20-%20detection%20scope%20and%20unmeasured%20performance.md)

- Microsoft says agent Learning Mode suppresses behavioral alerts without sufficient activity history; it provides a separate early-life detector, without a published residual miss rate. [ID Protection for agents f2](../sources/AI%20infrastructure%20security/2026-10-16/Entra%20agent%20identity%20protection%20-%20advertised%20offline%20detections.md)

- AWS’s GuardDuty exfiltration-anomaly row covers CloudTrail management operations only; other credential-exfiltration rows have different data-event coverage, so the catalogue cannot be treated as uniform visibility. [GuardDuty IAM finding types f2](../sources/AI%20infrastructure%20security/2026-10-16/GuardDuty%20IAM%20detections%20-%20workload%20credential%20exfiltration%20scope%20and%20adaptation.md)

- Google’s service-account New Geography and New User Agent findings are unavailable for project-level activations; the detector catalogue specifies configuration boundaries rather than measured sensitivity. [Overview of Event Threat Detection f2](../sources/AI%20infrastructure%20security/2026-10-16/Google%20Event%20Threat%20Detection%20-%20service-account%20and%20agent%20coverage%20limits.md)

### Synthetic checks and timing claims

- Microsoft’s leaked-workload-credential simulation expects a detection in about eight hours; it checks deliberate credential exposure, without a latency distribution or test of in-role misuse. [Simulate risk detections in Microsoft Entra ID Protection f2](../sources/AI%20infrastructure%20security/2026-10-16/Entra%20workload%20credential%20exposure%20simulation%20-%20eight-hour%20provider%20expectation.md)

- Google describes Event Threat Detection latency as generally under 15 minutes from log creation to finding availability, rather than from malicious action to discovery. [When to expect findings in Security Command Center f1](../sources/AI%20infrastructure%20security/2026-10-16/Google%20Security%20Command%20Center%20-%20detection%20latency%20boundaries.md)

- Google’s Agent Platform test recipe deliberately triggers detectors and checks for findings using a demo agent simulating malicious activity; it reports no adaptive-attack sensitivity result. [Test Agent Platform Threat Detection f1](../sources/AI%20infrastructure%20security/2026-10-16/Google%20agent%20threat%20detection%20tests%20-%20synthetic%20triggers%20without%20measured%20recall.md)

### Operational mechanisms and suggested controls

- The NCSC-led joint advisory recommends unused service-account canaries as a high-confidence signal, without publishing measured sensitivity or false-alarm results. [SVR Cyber Actors Adapt Tactics for Initial Cloud Access f2](../sources/AI%20infrastructure%20security/2026-10-16/SVR%20cloud-access%20advisory%20-%20service-account%20canaries%20and%20token-abuse%20guidance.md)

## Views

## Contradictions

The records use different populations, legal statuses and endpoints. No additional direct contradiction is identified in this organizing pass.

## Key numbers

- **15 minutes.** Google’s general log-to-finding expectation, without an attack-to-discovery distribution. [When to expect findings in Security Command Center f1](../sources/AI%20infrastructure%20security/2026-10-16/Google%20Security%20Command%20Center%20-%20detection%20latency%20boundaries.md)

- **524/538.** Human agreement on sampled completed-harm labels in MOLE; the validation sample has no refusals. [MOLE: Detecting Insider Threats in AI Agents f2](../sources/AI%20infrastructure%20security/2026-10-16/MOLE%20-%20detecting%20misuse%20by%20AI%20agents%20with%20valid%20credentials.md)

## Open questions

## Gaps

Independent deployment sensitivity, representative false alarms, end-to-end harm-prevention timing and comparable coverage of managed identities remain missing. Synthetic triggerability and downstream runtime alerts cannot establish those endpoints.

## Sources

- [GuardDuty IAM finding types](../sources/AI%20infrastructure%20security/2026-10-16/GuardDuty%20IAM%20detections%20-%20workload%20credential%20exfiltration%20scope%20and%20adaptation.md) · tier 1 · webpage · undated
- [ID Protection for agents](../sources/AI%20infrastructure%20security/2026-10-16/Entra%20agent%20identity%20protection%20-%20advertised%20offline%20detections.md) · tier 1 · webpage · 2026
- [MOLE: Detecting Insider Threats in AI Agents](../sources/AI%20infrastructure%20security/2026-10-16/MOLE%20-%20detecting%20misuse%20by%20AI%20agents%20with%20valid%20credentials.md) · tier 1 · paper · 2026
- [Overview of Event Threat Detection](../sources/AI%20infrastructure%20security/2026-10-16/Google%20Event%20Threat%20Detection%20-%20service-account%20and%20agent%20coverage%20limits.md) · tier 1 · webpage · 2026
- [Securing workload identities](../sources/AI%20infrastructure%20security/2026-10-16/Entra%20workload%20identity%20protection%20-%20detection%20scope%20and%20unmeasured%20performance.md) · tier 1 · webpage · 2025
- [Security alert: Attack campaign involving stolen OAuth user tokens issued to two third-party integrators](../sources/AI%20infrastructure%20security/2026-10-16/GitHub%20stolen%20OAuth%20tokens%20-%20AWS-key%20detection%20and%20retrospective%20campaign%20discovery.md) · tier 1 · post · 2022
- [\[Security Advisory\] Supply Chain Attack on reviewdog GitHub Actions during a specific time period](../sources/AI%20infrastructure%20security/2026-10-16/reviewdog%20token%20abuse%20-%20external%20discovery%20and%20unavailable%20public%20tag%20logs.md) · tier 2 · post · 2025
- [Harden-Runner detection: tj-actions/changed-files action is compromised](../sources/AI%20infrastructure%20security/2026-10-16/tj-actions%20Harden-Runner%20detection%20-%20runtime%20anomaly%20after%20bot-token%20abuse.md) · tier 2 · post · 2025
- [Investigation of Cloud Workload Security: Development and Evaluation of Micro-Attacks to Assess the Threat Detection Capabilities of Microsoft Azure](../sources/AI%20infrastructure%20security/2026-10-16/Azure%20workload%20micro-attacks%20-%20controlled%20detection%20test%20and%20credential-theft%20limits.md) · tier 2 · report · 2025
- [Security Analysis of Azure Active Directory Logs using Machine Learning](../sources/AI%20infrastructure%20security/2026-10-16/Azure%20AD%20log%20anomaly%20detection%20-%20service-account%20filtering%20and%20OAuth%20consent%20tests.md) · tier 2 · report · 2023
- [Test Agent Platform Threat Detection](../sources/AI%20infrastructure%20security/2026-10-16/Google%20agent%20threat%20detection%20tests%20-%20synthetic%20triggers%20without%20measured%20recall.md) · tier 2 · webpage · 2026
- [When to expect findings in Security Command Center](../sources/AI%20infrastructure%20security/2026-10-16/Google%20Security%20Command%20Center%20-%20detection%20latency%20boundaries.md) · tier 2 · webpage · 2026
- [AT&T Inc. Form 8-K — Item 1.05 Material Cybersecurity Incidents (July 12, 2024)](../sources/AI%20infrastructure%20security/2026-10-16/AT%26T%20Snowflake%20disclosure%20-%20attacker%20claim%20rather%20than%20monitoring%20discovery.md) · tier 3 · report · 2024
- [Simulate risk detections in Microsoft Entra ID Protection](../sources/AI%20infrastructure%20security/2026-10-16/Entra%20workload%20credential%20exposure%20simulation%20-%20eight-hour%20provider%20expectation.md) · tier 3 · webpage · 2026
- [SVR Cyber Actors Adapt Tactics for Initial Cloud Access](../sources/AI%20infrastructure%20security/2026-10-16/SVR%20cloud-access%20advisory%20-%20service-account%20canaries%20and%20token-abuse%20guidance.md) · tier 3 · report · 2024
- [Someone Else Is Using Your AI](../sources/AI%20infrastructure%20security/2026-11-04/Someone%20Else%20Is%20Using%20Your%20AI.md) · tier 2 · post · 2026
