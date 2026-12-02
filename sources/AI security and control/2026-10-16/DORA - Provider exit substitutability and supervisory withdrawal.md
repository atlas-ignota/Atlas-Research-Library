---
type: source
kind: legislation
title: "Regulation (EU) 2022/2554 of the European Parliament and of the Council of 14 December 2022 on digital operational resilience for the financial sector and amending Regulations (EC) No 1060/2009, (EU) No 648/2012, (EU) No 600/2014, (EU) No 909/2014 and (EU) 2016/1011"
author: ["European Parliament","Council of the European Union"]
issued: 2022-12-14
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/eli/reg/2022/2554/oj/eng"
report-number: "Regulation (EU) 2022/2554"
accessed: 2026-10-16
tier: 1
areas: ["AI security and control"]
topics: ["Third-party service exits and continuity of customer state"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Regulation (EU) 2022/2554 of the European Parliament and of the Council of 14 December 2022 on digital operational resilience for the financial sector and amending Regulations (EC) No 1060/2009, (EU) No 648/2012, (EU) No 600/2014, (EU) No 909/2014 and (EU) 2016/1011

**Provenance.** Official original English DORA text retrieved from EUR-Lex on 2026-10-16. Read Articles 3(21), 28–31, 33, 35 and 42 for provider dependency and withdrawal; this note does not claim to review every provision. Full legal title also specifies amendments to Regulations 1060/2009, 648/2012, 600/2014, 909/2014 and 2016/1011.

**Who is behind it.** Binding EU legislation adopted by Parliament and Council. Authoritative for the legal duties, with no empirical evidence that compliance produces a successful migration. Its protection of continuity makes a supervisor-directed withdrawal a managed process with safeguards.

## Facts

- Covered financial entities retain responsibility: "at all times, remain fully responsible" (Art. 28(1)(a)). As of original law accessed 2026-10-16; original legal text. ICT services are broadly defined as ongoing digital/data services in Art. 3(21); the relevant duty does not depend on the supplier first being designated critical. ^f1
- For ICT supporting critical or important functions, exit plans must be "comprehensive, documented" and "sufficiently tested and reviewed periodically" (Art. 28(8), with proportionality criteria in Art. 4(2)). Entities must identify alternatives, plan secure and integral transfer of services/data or reintegration, and maintain continuity contingency measures. Same as-of date; original law. ^f2
- The required exit outcome includes no "limiting compliance with regulatory requirements" (Art. 28(8)(b)), alongside avoiding business disruption and harm to client-service continuity/quality. Same as-of date; original law. This makes lawful service delivery part of exit feasibility. ^f3
- Before contracting, concentration assessment must consider a provider "that is not easily substitutable" (Art. 29(1)(a)), connected providers and multiple arrangements; Art. 29(2) adds insolvency/data recovery, third-country enforcement/data protection and subcontracting-chain risks. Same as-of date; original law. It requires weighing alternatives' costs and benefits, not a universal multi-provider mandate. ^f4
- Critical-function contracts require a "mandatory adequate transition period" (Art. 30(3)(f)) for continuing service and migration or insourcing. Art. 30(2)(d),(h) requires accessible data return and termination rights/notice periods. Same as-of date; original law. ^f5
- Provider designation considers "lack of real alternatives, even partial" and migration cost, time, resources and added risk (Art. 31(2)(d)). Lead Overseer assessment includes "data portability, application portability and interoperability" enabling termination (Art. 33(3)(f)); Art. 35 authorises information requests, investigations, inspections and recommendations. Same as-of date; original law. ^f6
- A financial entity's competent authority may, "as a measure of last resort", require suspension or contractual termination (Art. 42(6)). Art. 42(8) requires it to consider continuity risk and "grant financial entities the necessary period of time" to deploy exit/transition plans; Art. 42(9) requires provider cooperation. Same as-of date; original law. This is a power and procedure, not evidence it has been used against an AI provider. ^f7

## Views

- No empirical forecast is relied on. **Library inference:** the transferable mechanism is to require a lawful, resourced alternative before dependency becomes critical, and connect withdrawal authority to migration capacity. DORA does not establish that an API-compatible alternative can deliver the same financial service safely. ^v1

## Summary

DORA joins three levels of intervention: a financial entity must manage its own supplier dependency; contracts must preserve practical transition rights; and authorities can oversee designated critical ICT suppliers. The exit duty in Article 28 applies to ICT services supporting a critical or important function even when their supplier is not a designated critical provider. The designation test is separate and explicitly recognises proprietary technology and difficult migration.

An exit plan must address provider failure, degradation, interrupted or failed service, material deployment risks and termination. The financial entity must identify alternatives, plan the movement of data and services, and keep continuity measures available. The contract must provide time for migration and access to recoverable data. These requirements do not prescribe one universal recovery clock or insist every firm run an active second provider.

The oversight framework gives the Lead Overseer access and recommendation powers. The entity's competent authority, rather than the Lead Overseer acting alone, can ultimately require it to stop using or terminate the provider. The authority must consider the damage withdrawal could cause and allow necessary time for transition. This is especially relevant to emergency model withdrawal: legal power to stop use and operational ability to replace it are different requirements, and the law explicitly accommodates their tension.

## Key numbers

- No measured exit duration, migration success rate or universal maximum switching time appears in the cited provisions.
- Article 42(1) gives the critical provider 60 calendar days to notify its intention to follow recommendations or explain refusal. This is a recommendation-response clock, not a migration deadline.

## Methods and limits

- Primary legal reading, not an implementation audit. Provisions cited from the original instrument; no claim of an exhaustive amendment analysis.
- Sufficiently tested is proportionate; it does not by itself specify a complete live migration. The related RTS and ECB guide give further detail.

## 2026-10-16 — codex-1 — gpt-6 (Codex): observed withdrawal search

**Provenance.** Re-read Article 42(4), (6)–(10) in this note’s archived legal text; searched public EBA/ESMA, Bank of England and FCA materials and exact Article 42/AI-provider terms. Detailed search scope and negative finding are in logs/codex-1.md, intermediary-exit run.

- Article 42(4) requires notice of the possibility of a suspension/termination decision “within 60 calendar days” after receipt, absent appropriate contractual arrangements addressing the risks. As of original text read 2026-10-16; original legal provision. This is distinct from the provider’s Article 42(1) recommendation-response clock and from a measured or guaranteed exit grace period. ^c1-20261016-f1

- **Search finding, not proof of non-use:** no named public Article 42 suspension/termination case, AI-provider withdrawal order, or authority-granted continuity exception was located. [[DORA oversight guide - Nonpublic recommendations and remedial timelines]] explains that recommendations and some follow-up opinions are nonpublic; its 3–6-month/1–2-year examples concern remediation, not exit time. ^c1-20261016-v1

- **Library inference:** the closest retrieved observed discontinuity is [[CFPB v Synapse - Complaint on missing records and frozen funds]], with some distributions taking over eight months. That is a failed intermediary, not use of DORA. [[Lineage Bank - FDIC consent order January 2024]] and [[Thread Bank - FDIC consent order May 2024]] establish planning duties; neither orders a named fintech removed. ^c1-20261016-v2

## 2026-10-17 — codex-2 — gpt-6: threat-led penetration testing

**Provenance.** Read Articles 26–27 and 64 in the complete official legal text preserved with this work. This adds TLPT provisions without replacing the existing provider-exit reading or topics. Original legal requirements; not implementation evidence.

- Selected non-micro entities outside the simplified Article 16 regime must test "at least every 3 years"; authorities may alter frequency for risk/operational circumstances (Art.26(1)). As of original law read 2026-10-17. Coverage is selected entities, not every DORA-regulated firm. ^c2-20261017-tlpt-f1
- Tests cover several/all critical or important functions on "live production systems", including relevant outsourced services; competent authorities validate scope (Art.26(2–5)). Same legal edition; original duty. ^c2-20261017-tlpt-f2
- Internal teams require approval, sufficient resources, conflict safeguards and an external intelligence provider (Art.27(2)); entities using them must hire external testers "every three tests" (Art.26(8)). Significant credit institutions must use external testers only. Same edition; original eligibility rules. ^c2-20261017-tlpt-f3
- Testers need reputability, technical/organisational expertise, certification by a Member State accreditation body **or** adherence to formal codes/ethical frameworks ("or adhere"), independent assurance of risk management and professional indemnity insurance (Art.27(1)). The accreditation route is an alternative, not an exclusive EU supplier list. Same edition; original requirements. ^c2-20261017-tlpt-f4
- Entities submit findings, agreed plans and compliance evidence; an attestation supports "mutual recognition" (Art.26(6–7)). Recital 61 says it should not be treated as supervisory endorsement. Same edition; required process, not a protection certificate or verified closure count. ^c2-20261017-tlpt-f5
- DORA applies from "17 January 2025" (Art.64). Separately, the final [[DORA TLPT technical standards - Regulation 2025-1190]] was published 18 June 2025 and entered into force 8 July 2025 by its Article 17 calendar rule. ^c2-20261017-tlpt-f6

**Reading limit.** No public aggregate access/detection or verified repair-effectiveness dataset is supplied by these legal provisions.
