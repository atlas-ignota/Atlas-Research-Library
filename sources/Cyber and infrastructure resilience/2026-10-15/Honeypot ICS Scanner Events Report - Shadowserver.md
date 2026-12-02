---
type: source
kind: webpage
title: "CRITICAL: Honeypot ICS Scanner Events Report"
author: ["The Shadowserver Foundation"]
publisher: "The Shadowserver Foundation"
link: "https://www.shadowserver.org/what-we-do/network-reporting/honeypot-ics-scanner-events-report/"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Utility deception deployments and operating capacity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CRITICAL: Honeypot ICS Scanner Events Report

**Provenance.** Operator's current report specification, found by searching national-CERT sensor feeds. Read description, field definitions and example schema. Description updated August 16, 2024; no issue date inferred. Not the library's separate Accessible ICS Report, which concerns discovery of exposed services.

**Who is behind it.** Shadowserver operates the collection/reporting service. Authoritative about its feed design; the documentation supplies no independent detection-performance evaluation or OT-specific operating budget.

## Facts

- The feed covers "scanning activity against Industrial Control System (ICS) sensors (honeypots)" (Description). Original operational specification, accessed October 15, 2026. ^f1
- Its origin is "the EU Horizon 2020 SISSDEN Project" (Description). Original operator attribution; the [CORDIS record](https://cordis.europa.eu/project/id/700176/reporting/en) separately documents project funding. ^f2

## Views

- Shadowserver warns that scans may be benign and HTTP-aware ICS decoys may receive attacks unrelated to ICS (Description). It therefore does not equate the feed's critical severity label with proven industrial exploitation. ^v1

## Summary

The export records scan sources and requests, connection state, sensor identifiers, and protocol-specific details such as Modbus function and slave identifiers. It is an existing route from decoy telemetry to network-owner and national-CERT response.

## Key numbers

- Description revision: August 16, 2024.
- No fleet size, lifetime, attack yield or unit-cost denominator in this page.

## Methods and limits

A current documentation page establishes an offered reporting product, not measured uptime for every sensor through today. Example timestamps and addresses are illustrative, not historical observations. Scan sources may be researchers. No AI/human/script classifier or process-aware engagement is documented.
