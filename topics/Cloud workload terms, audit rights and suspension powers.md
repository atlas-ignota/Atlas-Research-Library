---
type: topic
title: "Cloud workload terms, audit rights and suspension powers"
areas: ["AI infrastructure security"]
updated: 2026-10-20
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Cloud workload terms, audit rights and suspension powers

**Scope.** Provider contracts and acceptable-use rules reaching customer applications, models and rented infrastructure; investigation rights, notice conditions and retained customer duties. [[Cloud-provider safeguards and enforcement coverage]] covers the wider enforcement and compute-coverage question; [[Cloud account verification and payment gates]] covers onboarding; [[Private authority and advance agreements for AI shutdown]] covers negotiated authority beyond these public templates.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **Several contracts expressly reach customer software or models.** Alibaba includes content run on its services; Core42 GPUaaS requires software records; HUMAIN includes models and workloads in Buyer Input. These establish contractual scope ([Alibaba f1](../sources/AI%20infrastructure%20security/2026-10-19/Alibaba%20Cloud%20membership%20agreement%20-%20Customer-run%20content%20and%20suspension.md), [Core42 f1](../sources/AI%20infrastructure%20security/2026-10-19/Core42%20GPUaaS%20terms%20-%20Customer%20software%20records%20and%20suspension.md), [HUMAIN f1](../sources/AI%20infrastructure%20security/2026-10-19/HUMAIN%20Marketplace%20terms%20-%20Discretionary%20buyer%20KYC%20and%20model%20inputs.md)).

- **Reserved inspection and suspension powers differ from promised monitoring.** Huawei, Tencent and Vultr disclaim an obligation to investigate; Scaleway disclaims general monitoring ([Huawei f2](../sources/AI%20infrastructure%20security/2026-10-19/Huawei%20Cloud%20international%20AUP%20-%20Customer%20traffic%20and%20investigation%20rights.md), [Tencent f3](../sources/AI%20infrastructure%20security/2026-10-19/Tencent%20Cloud%20AUP%20-%20General%20workloads%20and%20integrated%20AI%20restrictions.md), [Vultr f1](../sources/AI%20infrastructure%20security/2026-10-19/Vultr%20Acceptable%20Use%20Policy%20-%20Archived%202022%20edition%20and%20abuse%20reporting.md), [Scaleway f3](../sources/AI%20infrastructure%20security/2026-10-19/Scaleway%20General%20Terms%202026%20-%20Infrastructure%20scope%20and%20conditional%20identity%20checks.md)).

- **Audit notice and ordinary cure periods are specific conditions.** Core42 gives at least thirty days for its model audits; Crusoe gives twenty-four hours to correct ordinary AUP breaches while separately allowing immediate suspension in specified cases ([Core42 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Core42%20AI%20Cloud%20Services%20Agreement%20-%20Customer%20model%20audits%20and%20due%20diligence.md), [Crusoe f2](../sources/AI%20infrastructure%20security/2026-10-19/Crusoe%20Cloud%20Platform%20Terms%20-%20Customer%20application%20review%20and%20suspension.md)).

- **Retention settings and safety rights have separate scopes.** Fireworks reserves screening despite ZDR; Together reserves usage monitoring alongside prospective ZDR settings ([Fireworks f1](../sources/AI%20infrastructure%20security/2026-10-19/Fireworks%20Terms%20-%20Safety%20screening%20rights%20and%20zero%20retention%20scope.md), [Together f2-f3](../sources/AI%20infrastructure%20security/2026-10-19/Together%20AI%20Terms%20-%20Third-party%20infrastructure%20and%20abuse%20monitoring%20rights.md)).

## Facts

### Customer software and end-user scope

- Alibaba's September 2026 agreement includes content run on the services and permits suspension for customer or end-user breaches; its information requests support risk, fraud and compliance checks, without describing universal signup execution ([Alibaba 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Alibaba%20Cloud%20membership%20agreement%20-%20Customer-run%20content%20and%20suspension.md)).
- Baidu assigns installed third-party applications to the customer, makes required real-name authentication a service gate and reserves restriction or suspension following compliance review ([Baidu 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Baidu%20AI%20Cloud%20user%20agreement%20-%20Real-name%20checks%20and%20customer%20applications.md)).
- Baidu's 2022 information-security rules cover listed cloud products and resellers, permit account bans and provide a reporting route; the rules publish no action counts or numeric response SLA ([Baidu 2022 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Baidu%20information%20security%20rules%20-%20Product%20scope%20reporting%20and%20account%20penalties.md)).
- Crusoe's August 2026 AUP extends restrictions to third parties and end users, prohibits harmful code and unauthorized access, and links an abuse-reporting form ([Crusoe 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Crusoe%20Acceptable%20Use%20Policy%20-%20End-user%20coverage%20and%20abuse%20reports.md)).
- Oracle's June 2023 US cloud agreement includes software run on or through services, prohibits injury-causing use and reserves suspension for AUP breaches and significant threats ([Oracle 2023 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Oracle%20Cloud%20Services%20Agreement%20-%20AUP%20and%20suspension%20of%20customer%20workloads.md)).

### Inspection, notice and suspension conditions

- Scaleway's July 17, 2024 Instance Services conditions expressly include GPU Instances. Article 4.2 reserves suspension without notice for noncompliance with the preceding hardware/firmware/low-level configuration stipulations. This historical contract power has a stated trigger and does not establish an exercised AI-misuse intervention or measured stopping time. [Scaleway Instance Services 2024 f1-f2; Summary](../sources/AI%20infrastructure%20security/2026-10-19/Specific%20Conditions%20Applicable%20to%20Instance%20Services.md)

- Core42's AI Cloud template reserves audits of customer-trained models, including records and demonstrations, on at least thirty days' written notice. The defined scope does not expressly establish coverage of every imported inference-only model ([Core42 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Core42%20AI%20Cloud%20Services%20Agreement%20-%20Customer%20model%20audits%20and%20due%20diligence.md)).
- Core42 GPUaaS requires records of all software installed or executed and permits suspension of the platform or affected hardware for suspected noncompliance; no performed inspection is reported ([Core42 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Core42%20GPUaaS%20terms%20-%20Customer%20software%20records%20and%20suspension.md)).
- Crusoe reserves review of customer applications or data during compliance investigations. Ordinary AUP suspension follows an uncorrected twenty-four-hour request; separate clauses permit immediate suspension for specified risks ([Crusoe 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Crusoe%20Cloud%20Platform%20Terms%20-%20Customer%20application%20review%20and%20suspension.md)).
- HUMAIN's June 2026 marketplace terms include models, applications and workloads in Buyer Input, reserve removal and discretionary KYC even after registration, and leave applicability to every GPU/IaaS route unestablished ([HUMAIN 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/HUMAIN%20Marketplace%20terms%20-%20Discretionary%20buyer%20KYC%20and%20model%20inputs.md)).
- OVH US's May 2025 terms allow identity/payment-document requests and compliance verification and prohibit malware; the document does not establish routine checks of every applicant ([OVH US 2025 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/OVHcloud%20US%20Terms%20-%20Identity-document%20discretion%20and%20customer%20workload%20restrictions.md)).

### Monitoring, retention and filter responsibility

- Fireworks' July 2026 terms reserve safety screening despite ZDR and prohibit hiding identity; those obligations describe neither verification accuracy nor continuous screening coverage ([Fireworks 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Fireworks%20Terms%20-%20Safety%20screening%20rights%20and%20zero%20retention%20scope.md)).
- Google's October 2026 terms define Customer Model to include uploaded, fine-tuned or deployed customer models and assign responsibility for use, non-use or modification of safety filters to customers ([Google 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Google%20Cloud%20Service%20Specific%20Terms%20-%20Customer%20models%20and%20filter%20responsibility.md)).
- Huawei's international AUP reaches all transmitted traffic and reserves immediate account/service remedies while expressly declining an obligation to investigate ([Huawei 2022 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Huawei%20Cloud%20international%20AUP%20-%20Customer%20traffic%20and%20investigation%20rights.md)).
- OVH France's January 2025 contract reserves documentary account checks and emergency suspension while disclaiming prior content inspection. It is a France-specific contract, distinct from OVH US terms ([OVH 2025 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/OVHcloud%20France%20General%20Terms%20-%20Customer%20content%20checks%20and%20suspension.md)).
- Scaleway's April 2026 AI terms expressly include client-imported models, require identity/payment validation and reserve suspension for prohibited uses. Its no-logging language has temporary HTTP-content exceptions for detected malicious activity or service-quality incidents ([Scaleway 2026 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Scaleway%20AI%20Services%20terms%20-%20Imported%20models%20KYC%20and%20malicious-use%20restrictions.md)).
- Scaleway's general terms cover customer-deployed software, allow documentary verification at an unspecified consumption threshold and disclaim a general monitoring obligation ([Scaleway f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Scaleway%20General%20Terms%202026%20-%20Infrastructure%20scope%20and%20conditional%20identity%20checks.md)).
- Tencent's June 2026 AI terms reserve rather than require input/output monitoring and require customer agent controls including kill switches, rate limiting and error handling within the defined AI Services ([Tencent 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Tencent%20AI%20Service%20Terms%20-%20Provider%20AI%20scope%20and%20discretionary%20monitoring.md)).
- Tencent's July 2026 AUP covers nonpublic content and reserves investigation and blocking without an investigation duty. Its separate integrated-AI heading does not establish AI-specific inspection of every self-installed model ([Tencent 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Tencent%20Cloud%20AUP%20-%20General%20workloads%20and%20integrated%20AI%20restrictions.md)).
- Together's May 2026 terms cover third-party models running on its infrastructure, reserve usage monitoring and suspension, and separately permit prospective ZDR settings ([Together 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Together%20AI%20Terms%20-%20Third-party%20infrastructure%20and%20abuse%20monitoring%20rights.md)).
- Vultr's archived October 2022 AUP covers end users and reserves resource disablement or account suspension without assuming an investigation obligation; it is historical policy evidence ([Vultr 2022 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Vultr%20Acceptable%20Use%20Policy%20-%20Archived%202022%20edition%20and%20abuse%20reporting.md)).

## Views

## Contradictions

Scaleway's AI-specific identity requirement appears broader than the payment-only serverless quota allowance retained in [[Anonymous compute purchasing and know-your-customer controls]]. The source notes do not resolve product, version or implementation differences ([Scaleway f2](../sources/AI%20infrastructure%20security/2026-10-19/Scaleway%20AI%20Services%20terms%20-%20Imported%20models%20KYC%20and%20malicious-use%20restrictions.md)).

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

No executed customer agreement, performed audit, monitoring denominator, verified hostile-workload stop or stop-latency distribution is established by these templates. Audit notice does not establish an emergency suspension delay.

## Sources

- [Services Agreement - Core42 AI Cloud](../sources/AI%20infrastructure%20security/2026-10-19/Core42%20AI%20Cloud%20Services%20Agreement%20-%20Customer%20model%20audits%20and%20due%20diligence.md) · tier 1 · webpage
- [Specific Conditions Applicable to AI Services](../sources/AI%20infrastructure%20security/2026-10-19/Scaleway%20AI%20Services%20terms%20-%20Imported%20models%20KYC%20and%20malicious-use%20restrictions.md) · tier 1 · webpage · 2026

- [Alibaba Cloud International Website Membership Agreement](../sources/AI%20infrastructure%20security/2026-10-19/Alibaba%20Cloud%20membership%20agreement%20-%20Customer-run%20content%20and%20suspension.md) · tier 2 · webpage · 2026
- [百度智能云用户服务协议](../sources/AI%20infrastructure%20security/2026-10-19/Baidu%20AI%20Cloud%20user%20agreement%20-%20Real-name%20checks%20and%20customer%20applications.md) · tier 2 · webpage · 2026
- [信息安全规定 - 百度智能云](../sources/AI%20infrastructure%20security/2026-10-19/Baidu%20information%20security%20rules%20-%20Product%20scope%20reporting%20and%20account%20penalties.md) · tier 2 · webpage · 2022
- [GPUaaS Service Terms](../sources/AI%20infrastructure%20security/2026-10-19/Core42%20GPUaaS%20terms%20-%20Customer%20software%20records%20and%20suspension.md) · tier 3 · webpage
- [Acceptable Use Policy - Crusoe](../sources/AI%20infrastructure%20security/2026-10-19/Crusoe%20Acceptable%20Use%20Policy%20-%20End-user%20coverage%20and%20abuse%20reports.md) · tier 3 · webpage · 2026
- [Crusoe Cloud Platform Terms of Service](../sources/AI%20infrastructure%20security/2026-10-19/Crusoe%20Cloud%20Platform%20Terms%20-%20Customer%20application%20review%20and%20suspension.md) · tier 2 · webpage · 2026
- [Terms of Service - Fireworks](../sources/AI%20infrastructure%20security/2026-10-19/Fireworks%20Terms%20-%20Safety%20screening%20rights%20and%20zero%20retention%20scope.md) · tier 2 · webpage · 2026
- [Service Specific Terms](../sources/AI%20infrastructure%20security/2026-10-19/Google%20Cloud%20Service%20Specific%20Terms%20-%20Customer%20models%20and%20filter%20responsibility.md) · tier 2 · webpage · 2026
- [Acceptable Use Policy - Huawei Cloud international](../sources/AI%20infrastructure%20security/2026-10-19/Huawei%20Cloud%20international%20AUP%20-%20Customer%20traffic%20and%20investigation%20rights.md) · tier 2 · webpage · 2022
- [Marketplace Terms and Conditions - HUMAIN Marketplace Platform Buyer Terms and Conditions](../sources/AI%20infrastructure%20security/2026-10-19/HUMAIN%20Marketplace%20terms%20-%20Discretionary%20buyer%20KYC%20and%20model%20inputs.md) · tier 2 · webpage · 2026
- [Oracle Cloud Services Agreement (CSA Online v062223 US ENG)](../sources/AI%20infrastructure%20security/2026-10-19/Oracle%20Cloud%20Services%20Agreement%20-%20AUP%20and%20suspension%20of%20customer%20workloads.md) · tier 2 · report · 2023
- [Conditions générales de services - OVH France (version 16.0)](../sources/AI%20infrastructure%20security/2026-10-19/OVHcloud%20France%20General%20Terms%20-%20Customer%20content%20checks%20and%20suspension.md) · tier 3 · webpage · 2025
- [OVHcloud Terms of Service - OVH US LLC](../sources/AI%20infrastructure%20security/2026-10-19/OVHcloud%20US%20Terms%20-%20Identity-document%20discretion%20and%20customer%20workload%20restrictions.md) · tier 3 · webpage · 2025
- [General Terms of Services - Scaleway (2026 bilingual edition)](../sources/AI%20infrastructure%20security/2026-10-19/Scaleway%20General%20Terms%202026%20-%20Infrastructure%20scope%20and%20conditional%20identity%20checks.md) · tier 3 · webpage
- [AI Service Terms - Tencent Cloud International](../sources/AI%20infrastructure%20security/2026-10-19/Tencent%20AI%20Service%20Terms%20-%20Provider%20AI%20scope%20and%20discretionary%20monitoring.md) · tier 3 · webpage · 2026
- [Acceptable Use Policy - Tencent Cloud International](../sources/AI%20infrastructure%20security/2026-10-19/Tencent%20Cloud%20AUP%20-%20General%20workloads%20and%20integrated%20AI%20restrictions.md) · tier 2 · webpage · 2026
- [Terms of Service - Together AI](../sources/AI%20infrastructure%20security/2026-10-19/Together%20AI%20Terms%20-%20Third-party%20infrastructure%20and%20abuse%20monitoring%20rights.md) · tier 2 · webpage · 2026
- [Acceptable Use Policy - Vultr (October 31, 2022 edition)](../sources/AI%20infrastructure%20security/2026-10-19/Vultr%20Acceptable%20Use%20Policy%20-%20Archived%202022%20edition%20and%20abuse%20reporting.md) · tier 3 · webpage · 2022
- [Specific Conditions Applicable to Instance Services](../sources/AI%20infrastructure%20security/2026-10-19/Specific%20Conditions%20Applicable%20to%20Instance%20Services.md) · tier 2 · webpage · 2024