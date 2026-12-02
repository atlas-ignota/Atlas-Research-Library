---
type: topic
title: "Datacentre transport encryption and interception boundaries"
areas: ["AI infrastructure security"]
updated: 2026-11-17
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Datacentre transport encryption and interception boundaries

**Scope.** Internal service encryption, edge and interconnect MACsec, fallback, authentication failures and bulk-interception descriptions. [[Model-weight and datacentre security engineering]] covers joined protection and [[Hardware control authority and firmware recovery]] covers administrative control.

**Read this first.** This note organizes the linked library readings; it does not repeat their primary-source checks. Measurements, proposals, provider claims and legal instruments retain the dates and limits stated in those readings.

## Overview

- **Plaintext fallback.** AWS documents should-encrypt as the default for new MACsec-enabled connections, permitting plaintext fallback when negotiation fails. Point-to-point scope and key deletion qualify claims of continuously encrypted interconnect traffic. [AWS Direct Connect MACsec - Scope and plaintext fallback f2](../sources/AI%20infrastructure%20security/2026-10-17/AWS%20Direct%20Connect%20MACsec%20-%20Scope%20and%20plaintext%20fallback.md).
- **Authentication prerequisite.** Cisco disclosed an adjacent unauthenticated MACsec MKA authentication bypass in September 2018. Specified IOS XE versions and configurations bound this network-access vulnerability, rather than establishing universal failure of MACsec encryption. [Cisco MACsec MKA - EAP-TLS authentication bypass CVE-2018-15372 f1](../sources/AI%20infrastructure%20security/2026-10-17/Cisco%20MACsec%20MKA%20-%20EAP-TLS%20authentication%20bypass%20CVE-2018-15372.md).
- **Internal-service boundary.** Google describes network encryption for private-IP VM traffic within/among peered VPCs, excluding automatically protected external-IP traffic and customer interconnects. The documented boundary does not establish model-specific handoff assurance. [Google Cloud encryption in transit - Internal services and intercon f2](../sources/AI%20infrastructure%20security/2026-10-17/Google%20Cloud%20encryption%20in%20transit%20-%20Internal%20services%20and%20interconnect%20boundary.md).
- **Edge-link coverage.** Google documents Partner Interconnect MACsec between its edge and the provider's peering router, with customers arranging provider-network protection. The service description does not cover Google's internal network. [Google Cloud MACsec - Edge-link scope and layered encryption f2](../sources/AI%20infrastructure%20security/2026-10-17/Google%20Cloud%20MACsec%20-%20Edge-link%20scope%20and%20layered%20encryption.md).

- **Post-quantum deployment reports have path and denominator limits.** Google separates internal deployment from then-unfinished public-API work; Cloudflare reports visitor traffic and origin populations separately. Neither measures protected AI-weight transfers. [Google 2025 f1-f2](../sources/AI%20infrastructure%20security/2026-11-05/Google%20Post-Quantum%20Deployment%20-%20Dated%20Scope%20and%20Migration%20Limits.md); [Cloudflare 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-11-05/Cloudflare%20Post-Quantum%20Visibility%20-%20Distinct%20Traffic%20Denominators.md)

## Facts

### Link scope, authentication and fallback

- AWS documents should-encrypt as the default for new MACsec-enabled connections, permitting plaintext fallback when negotiation fails. Point-to-point scope and key deletion qualify claims of continuously encrypted interconnect traffic. [AWS Direct Connect MACsec - Scope and plaintext fallback f2](../sources/AI%20infrastructure%20security/2026-10-17/AWS%20Direct%20Connect%20MACsec%20-%20Scope%20and%20plaintext%20fallback.md).
- Cisco disclosed an adjacent unauthenticated MACsec MKA authentication bypass in September 2018. Specified IOS XE versions and configurations bound this network-access vulnerability, rather than establishing universal failure of MACsec encryption. [Cisco MACsec MKA - EAP-TLS authentication bypass CVE-2018-15372 f1](../sources/AI%20infrastructure%20security/2026-10-17/Cisco%20MACsec%20MKA%20-%20EAP-TLS%20authentication%20bypass%20CVE-2018-15372.md).
- Google documents Partner Interconnect MACsec between its edge and the provider's peering router, with customers arranging provider-network protection. The service description does not cover Google's internal network. [Google Cloud MACsec - Edge-link scope and layered encryption f2](../sources/AI%20infrastructure%20security/2026-10-17/Google%20Cloud%20MACsec%20-%20Edge-link%20scope%20and%20layered%20encryption.md).

- IEEE's MAC Privacy amendment complements MACsec with padding and frame consolidation intended to reduce traffic-correlation leakage and conceal original addresses and sizes; its project description acknowledges efficiency and delay tradeoffs without quantifying a security guarantee. [IEEE 802.1 Working Group undated f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/IEEE%20MAC%20Privacy%20-%20Metadata%20protections%20beyond%20basic%20MACsec.md).
- Jean's October 2026 MACsec patch addresses packet-number wrap permitting AES-GCM nonce reuse during in-flight transmission; integration into net-next establishes a development-tree fix, without proving stable-release deployment, cloud applicability or demonstrated plaintext recovery. [Jean 2026 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Linux%20MACsec%20-%20Packet-number%20wrap%20and%20AES-GCM%20nonce%20reuse.md).
- Microsoft's December 2013 announcement promises encryption between datacentres for key services by the end of 2014 while noting some workloads already had it; the announcement establishes prospective scope and deadline, rather than completed fleet-wide protection. [Smith 2013 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Microsoft%20-%20Inter-data-centre%20encryption%20commitment%20December%202013.md).

- Cloudflare's September 29, 2026 account reports hybrid ML-KEM for about 70% of browser-generated visitor traffic and about 15% of connected origins. Traffic and origin populations have different denominators and cannot be combined into end-to-end coverage; outdated configurations can still negotiate classical cryptography despite origin support. Counts and observation windows are unstated. [Cloudflare 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-11-05/Cloudflare%20Post-Quantum%20Visibility%20-%20Distinct%20Traffic%20Denominators.md)

### Internal traffic and interconnect exclusions

- Gmail asserted internal encryption, including inter-datacentre messages, in March 2014. This operator deployment claim refers broadly to prior-summer disclosures rather than independently proving every path. [Gmail - Internal encryption announcement March 2014 f1](../sources/AI%20infrastructure%20security/2026-10-17/Gmail%20-%20Internal%20encryption%20announcement%20March%202014.md).
- Google describes network encryption for private-IP VM traffic within/among peered VPCs, excluding automatically protected external-IP traffic and customer interconnects. The documented boundary does not establish model-specific handoff assurance. [Google Cloud encryption in transit - Internal services and intercon f2](../sources/AI%20infrastructure%20security/2026-10-17/Google%20Cloud%20encryption%20in%20transit%20-%20Internal%20services%20and%20interconnect%20boundary.md).

- The September 2013 report dates Google's inter-site encryption approval to 2012 and acceleration to June 2013; that chronology prevents attributing the entire initiative to a later surveillance disclosure. [Timberg 2013 f1](../sources/AI%20infrastructure%20security/2026-10-17/Google%20link%20encryption%20-%20Reported%20acceleration%20before%20MUSCULAR%20disclosure.md).
- The historical NSA Google architecture sketch places SSL termination at the front end and labels linked internal datacentre traffic cleartext; this agency depiction explains a potential boundary between encrypted user connections and inter-site traffic rather than establishing current provider transport configuration. [National Security Agency undated f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/NSA%20Current%20Efforts%20-%20Google%20cleartext%20boundary.md).
- AWS documents optional inter-container encryption for distributed training traffic carrying model-related information, while warning that communication patterns can increase training time and cost; the guide describes a configurable control rather than measured protection uptake. [Amazon Web Services undated f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/SageMaker%20-%20Configurable%20encryption%20of%20weight-bearing%20training%20traffic.md).

- Yahoo's November 18, 2013 announcement promises encryption of all inter-datacentre information by the end of Q1 2014; that is a prospective deadline, distinct from its separate Mail HTTPS target. [Our Commitment to Protecting Your Information f1](../sources/AI%20infrastructure%20security/2026-10-17/Yahoo%20-%20Inter-data-centre%20encryption%20commitment%20November%202013.md)

- Yahoo's April 2, 2014 update says inter-datacentre traffic was fully encrypted as of March 31; this is a dated operator completion claim for that path, not completion of every encryption project. [Status Update: Encryption at Yahoo f1](../sources/AI%20infrastructure%20security/2026-10-17/Yahoo%20-%20Inter-data-centre%20encryption%20completion%20March%202014.md)

- Google's October 30, 2025 announcement says internal ML-KEM network encryption safeguards all Google and selected Cloud-native services by default, while public APIs needing protection beyond that stack remained migration work. This dated vendor scope claim supplies neither a traffic denominator nor model-weight-transfer coverage. [Porter and Peters 2025 f1-f2](../sources/AI%20infrastructure%20security/2026-11-05/Google%20Post-Quantum%20Deployment%20-%20Dated%20Scope%20and%20Migration%20Limits.md)

### Bulk interception and filtering

- The European Court repeats selector and bearer-subset bulk-interception architecture from a 2015 ISC report. Judicial description separates access, filtering and retention, without independently auditing 2021 operations. [Big Brother Watch - Bulk cable interception and filtering in the 20 f2](../sources/AI%20infrastructure%20security/2026-10-17/Big%20Brother%20Watch%20-%20Bulk%20cable%20interception%20and%20filtering%20in%20the%202021%20judgment.md).

- The Washington Post's October 2013 Snowden-document reporting describes NSA/GCHQ interception of private links connecting Yahoo and Google datacentres, providing an attributed historical disclosure of an inter-site boundary rather than a measurement of current provider transit protection. [Gellman 2013 f1](../sources/AI%20infrastructure%20security/2026-10-17/MUSCULAR%20-%20Washington%20Post%20disclosure%20October%202013.md).
- The NSA weekly excerpt reports collection of Yahoo account-replication traffic including attachments and describes constraints on a daily content allocation; its allocation figure is not total intercepted volume, and the internal account says operators did not know why the underlying transfers occurred. [National Security Agency 2013 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/NSA%20MUSCULAR%20-%20Narchive%20collection%20and%20volume%20reduction.md).
- The Guardian's 2013 TEMPORA disclosure describes intelligence collection from fibre-optic cables, supplying an interception precedent without specifying encryption coverage or proving that any particular present datacentre link can be decrypted. [MacAskill 2013 f1](../sources/AI%20infrastructure%20security/2026-10-17/TEMPORA%20-%20Guardian%20disclosure%20June%202013.md).

## Views

## Contradictions

## Key numbers

## Open questions

None linked.

## Gaps

No source supplies a joined independent audit of every model-weight handoff across customer, carrier, edge and internal paths, including failures and key retirement.

## Sources

- [Encryption in transit for Google Cloud](../sources/AI%20infrastructure%20security/2026-10-17/Google%20Cloud%20encryption%20in%20transit%20-%20Internal%20services%20and%20interconnect%20boundary.md) · tier 1 · "webpage" · undated
- [MACsec for Cloud Interconnect overview](../sources/AI%20infrastructure%20security/2026-10-17/Google%20Cloud%20MACsec%20-%20Edge-link%20scope%20and%20layered%20encryption.md) · tier 1 · "webpage" · undated
- [Is your domain using post-quantum encryption? Now you can see for yourself](../sources/AI%20infrastructure%20security/2026-11-05/Cloudflare%20Post-Quantum%20Visibility%20-%20Distinct%20Traffic%20Denominators.md) · tier 1 · article · 2026
- [PQC in plaintext: How we're helping customers prepare for a quantum-safe future](../sources/AI%20infrastructure%20security/2026-11-05/Google%20Post-Quantum%20Deployment%20-%20Dated%20Scope%20and%20Migration%20Limits.md) · tier 1 · article · 2025
- [\[PATCH net v2\] macsec: prevent AES-GCM nonce reuse after packet number wrap](../sources/AI%20infrastructure%20security/2026-10-17/Linux%20MACsec%20-%20Packet-number%20wrap%20and%20AES-GCM%20nonce%20reuse.md) · tier 2 · "post" · 2026
- [802.1AEdk: MAC Privacy protection](../sources/AI%20infrastructure%20security/2026-10-17/IEEE%20MAC%20Privacy%20-%20Metadata%20protections%20beyond%20basic%20MACsec.md) · tier 2 · "webpage" · undated
- [Case of Big Brother Watch and Others v. the United Kingdom (Grand Chamber)](../sources/AI%20infrastructure%20security/2026-10-17/Big%20Brother%20Watch%20-%20Bulk%20cable%20interception%20and%20filtering%20in%20the%202021%20judgment.md) · tier 2 · "report" · 2021
- [Cisco IOS XE Software MACsec MKA Using EAP-TLS Authentication Bypass Vulnerability](../sources/AI%20infrastructure%20security/2026-10-17/Cisco%20MACsec%20MKA%20-%20EAP-TLS%20authentication%20bypass%20CVE-2018-15372.md) · tier 2 · "webpage" · 2018
- [Current Efforts - Google](../sources/AI%20infrastructure%20security/2026-10-17/NSA%20Current%20Efforts%20-%20Google%20cleartext%20boundary.md) · tier 2 · "report" · undated
- [MAC Security in Direct Connect](../sources/AI%20infrastructure%20security/2026-10-17/AWS%20Direct%20Connect%20MACsec%20-%20Scope%20and%20plaintext%20fallback.md) · tier 2 · "webpage" · undated
- [NSA: Special Operations Weekly Excerpt](../sources/AI%20infrastructure%20security/2026-10-17/NSA%20MUSCULAR%20-%20Narchive%20collection%20and%20volume%20reduction.md) · tier 2 · "report" · 2013
- [Our Commitment to Protecting Your Information](../sources/AI%20infrastructure%20security/2026-10-17/Yahoo%20-%20Inter-data-centre%20encryption%20commitment%20November%202013.md) · tier 2 · "post" · 2013
- [Protect Communications Between ML Compute Instances in a Distributed Training Job](../sources/AI%20infrastructure%20security/2026-10-17/SageMaker%20-%20Configurable%20encryption%20of%20weight-bearing%20training%20traffic.md) · tier 2 · "webpage" · undated
- [Protecting customer data from government snooping](../sources/AI%20infrastructure%20security/2026-10-17/Microsoft%20-%20Inter-data-centre%20encryption%20commitment%20December%202013.md) · tier 2 · "post" · 2013
- [Status Update: Encryption at Yahoo](../sources/AI%20infrastructure%20security/2026-10-17/Yahoo%20-%20Inter-data-centre%20encryption%20completion%20March%202014.md) · tier 2 · "post" · 2014
- [Staying at the forefront of email security and reliability: HTTPS-only and 99.978 percent availability](../sources/AI%20infrastructure%20security/2026-10-17/Gmail%20-%20Internal%20encryption%20announcement%20March%202014.md) · tier 2 · "post" · 2014
- [GCHQ taps fibre-optic cables for secret access to world's communications](../sources/AI%20infrastructure%20security/2026-10-17/TEMPORA%20-%20Guardian%20disclosure%20June%202013.md) · tier 3 · "article" · 2013
- [Google encrypts data amid backlash against NSA spying](../sources/AI%20infrastructure%20security/2026-10-17/Google%20link%20encryption%20-%20Reported%20acceleration%20before%20MUSCULAR%20disclosure.md) · tier 3 · "article" · 2013
- [NSA infiltrates links to Yahoo, Google data centers worldwide, Snowden documents say](../sources/AI%20infrastructure%20security/2026-10-17/MUSCULAR%20-%20Washington%20Post%20disclosure%20October%202013.md) · tier 3 · "article" · 2013
