---
type: source
kind: report
title: "Data Protection Commission Annual Report 2024"
author: ["Data Protection Commission"]
issued: 2025
publisher: "Data Protection Commission, Ireland"
link: "https://www.dataprotection.ie/sites/default/files/uploads/2025-06/DPC_Annual_Report_EN_Low_Res.pdf"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DPC annual report: Grok training dataset deletion

**Provenance.** Official annual report, read at printed p.85, the X Grok subsection. Found by following the DPC's September 2024 announcement, which described permanent cessation but did not itself spell out dataset deletion. Other annual-report chapters were not analyzed.

**Who is behind it.** Irish data-protection regulator describing its own intervention. More authoritative about its proceedings than media commentary; still not an independent technical erasure report.

## Facts

- The DPC says Twitter began training-related processing before identified mitigations were completed and initially declined its request to cease: "Twitter declined" (X Grok, p.85). As of the 2024 events reported in 2025; original regulator account. ^f1
- Following its urgent High Court application on August 8, Twitter undertook to cease processing the affected EU/EEA data. The report states "Twitter subsequently deleted the datasets" containing that data, and says proceedings were withdrawn in early September after deletion and a permanent undertaking (p.85). As of that account; original regulator-reported execution, not merely an issued order. ^f2

## Views

- The DPC judged that missing mitigations and lack of voluntary pause created an urgent risk to EU/EEA subjects' rights (p.85). This explains the court application; the report does not quantify risk or publish a technical deletion method. ^v1

## Summary

This is a later precedent involving training data for a general-purpose generative AI application. The DPC sought urgent court intervention after Twitter declined an informal cessation request. During proceedings Twitter gave an undertaking, then deleted the datasets in question, according to the regulator. That chronology is stronger evidence of an implemented data remedy than an announcement of a proposed restriction alone.

The report does not say that Grok's trained model weights were destroyed or that influence of the data was removed from an already trained model. It does not publish a list of dataset replicas, customer or x.AI-held copies, backup expiry rules, signed deletion certificate, or independent recovery testing. The correct evidence label is regulator-reported dataset deletion. It is not a verified universal model recall.

The proceedings ended by agreement after a permanent undertaking. This is different from a final adversarial finding of liability or a later financial penalty for violating a deletion order. The report mentions continued complaints under ordinary complaint procedures but discloses no such penalty in this subsection.

## Key numbers

- August 8, 2024: urgent High Court application; early September 2024: agreed withdrawal (p.85).
- No copy population, deleted-data quantity or technical verification result disclosed here.

## Methods and limits

Official retrospective institutional narrative; no underlying technical evidence annex obtained. Read the relevant subsection, not the full annual report. Precise dataset collection-window scope comes from the separate August undertaking announcement, not this page.
