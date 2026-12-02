---
type: "source"
kind: "standard"
title: "Guidance on cyber resilience for financial market infrastructures"
author: ["Committee on Payments and Market Infrastructures","Board of the International Organization of Securities Commissions"]
issued: "2016-06-29"
publisher: "Bank for International Settlements and IOSCO"
link: "https://www.bis.org/publications/guidance-cyber-resilience-financial-market-infrastructures.pdf"
report-number: "CPMI Papers No 146"
accessed: "2026-10-19"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Payment and settlement infrastructure outages and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Guidance on cyber resilience for financial market infrastructures

**Provenance.** Final June 2016 guidance, found through BIS searches and read in the helper's actual PDF text, especially scope, implementation, response/recovery and testing. BIS's landing page supplies the exact publication day. Legacy route: https://www.bis.org/cpmi/publ/d146.pdf.

**Who is behind it.** CPMI and IOSCO are the international standard setters for payment and securities infrastructure. The guidance supplements PFMI; it articulates desired resilience rather than reporting an operational demonstration.

## Facts

- Paragraph 6.2.2 requires design and testing for "safe resumption of critical operations" within two hours of disruption, including extreme but plausible scenarios, with settlement by day-end as a separate endpoint (p. 16). As of June 2016; original cyber guidance applying PFMI KC17.6. ^f1
- Paragraph 6.2.2 also says FMIs should "exercise judgment in effecting resumption" to avoid escalating risks to themselves or their ecosystem (p. 16). As of June 2016; original guidance. The text does not recommend reconnecting corrupted systems merely to satisfy the clock. ^f2
- Paragraph 6.2.3 requires planning for scenarios in which the two-hour objective "is not achieved", including prioritisation and potentially safe manual processing (p. 16). As of June 2016; original contingency requirement, not a replacement of the objective. ^f3
- Paragraph 1.3.4 required "concrete plans" within twelve months of publication to improve capability toward the two-hour objective (p. 8). As of June 2016; original implementation instruction. This was a planning deadline, not evidence all FMIs had achieved the capability by June 2017. ^f4
- The target group includes "systemically important payment systems", CSDs, securities settlement systems, CCPs and trade repositories (1.3.1, p. 7); authorities may extend coverage. As of June 2016; original scope. ^f5

## Views

- CPMI-IOSCO warns that automatic replication can propagate malware or corrupted data to backups, so conventional physical-disaster arrangements may fail under cyberattack (1.1.3(c), p. 5). This is a mechanism-based risk assessment, without a quantified probability. ^v1
- CPMI-IOSCO recommends transaction replay, independent reconciliation and safeguards for received and processed data; recovery point objectives should support critical-operation recovery time (6.3.2, p. 17). It also recommends advance agreements for obtaining clean participant data and coordination to limit contagion on resumption (6.4.1-6.4.2). ^v2

## Summary

The guidance makes the two-hour objective explicitly relevant to cyber disruptions and connects it to safety and data integrity. Critical operations should be able to resume within two hours even under extreme but plausible scenarios. Same-day completion of settlement remains important, but the text also requires judgement to avoid creating wider damage by restarting unsafe systems. Planning for a failure to meet the target, including manual alternatives and prioritisation of critical transactions, sits alongside the capability requirement.

Its technical reasoning explains why two sites and replicated data do not necessarily suffice. A cyberattack can corrupt both copies, enter through linked institutions or service providers, and turn recovery connections into a route for contagion. The proposed controls therefore include preserving transaction intent, replay, reconciliation, clean-data recovery and coordination across the ecosystem. Tests should cover the people and decisions involved in recovery as well as technology.

This standard is particularly useful for interpreting the distinction between ICBC's isolated systems, continued manual activity, resumption of client settlement connections, and later restoration of reliable books and records. The guidance itself supplies no recovery times for the incidents in this research item and does not establish that any named institution was within its direct scope.

## Key numbers

- Two-hour safe critical-operation recovery and day-end settlement: 6.2.2, p. 16.
- Concrete improvement plans within twelve months of publication: 1.3.4, p. 8.

## Methods and limits

- Principles-based guidance, not an engineering proof that the objective is feasible for every attack or an observed incident compliance audit.
- Full text unavailable: plain "All rights reserved" and no reuse licence for full-document redistribution. Copyright page permits only brief attributed excerpts (PDF p. 2).
