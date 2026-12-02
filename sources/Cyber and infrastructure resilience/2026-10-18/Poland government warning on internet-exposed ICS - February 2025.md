---
type: source
kind: webpage
title: "Komunikat Pełnomocnika Rządu do spraw Cyberbezpieczeństwa ws. ataków na przemysłowe systemy sterowania"
author: ["Gawkowski, Krzysztof","Ministry of Digital Affairs, Poland"]
issued: 2025-02-25
publisher: "Government of Poland"
link: "https://www.gov.pl/web/baza-wiedzy/komunikat-pelnomocnika-rzadu-do-spraw-cyberbezpieczenstwa-ws-atakow-na-przemyslowe-systemy-sterowania"
accessed: 2026-10-18
license: "CC BY-SA 4.0 (website text)"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Komunikat Pełnomocnika Rządu do spraw Cyberbezpieczeństwa ws. ataków na przemysłowe systemy sterowania

**Provenance.** Read the full government web statement and its recommendations; linked PDF not read separately. Found while tracing early Polish incidents. Full text: Poland government warning on internet-exposed ICS - February 2025 - Full text.

**Who is behind it.** Government cyber-security plenipotentiary and digital-affairs minister Krzysztof Gawkowski. This is an official aggregate warning with no victim list or published forensic evidence.

## Facts

- The opening confirms some attacks affected actual system operation and customers: "niektóre z tych ataków miały wpływ na rzeczywiste działanie systemów, a ich skutki odczuli odbiorcy usług" (opening paragraph). As of 25 February 2025; original government statement, no case dates or counts. ^f1
- The statement describes industrial devices connecting through cellular routers, where public IP identification leads to carriers rather than device owners (Ataki przez sieci komórkowe: "adresy IP wskazują na operatorów sieci mobilnych"). Same date; official explanation of a notification obstacle, not a measured failure rate. ^f2

## Views

- Gawkowski says activists often seek media attention, but the demonstrated customer consequences warrant action. He recommends removing direct WWW, VNC/RDP and industrial-configuration exposure, using VPN with MFA, reviewing contractor/modem access, segmentation, logging and incident reporting (recommendation sections). ^v1

## Summary

The statement confirms that Poland's early-2025 exposed-control attacks were not exclusively videos or website disruption: some affected the operation of real systems and were felt by service customers. It gives no named utility, exact event day, number of affected customers or actor-specific attribution. It therefore cannot validate every town subsequently listed in media coverage.

The mechanism and notification discussion is particularly useful for small operators. Devices attached through cellular routers may be discoverable at an IP address associated with the mobile provider, while the actual industrial owner is difficult to identify. The government's recommendation list addresses direct access, access through subcontractors and modems, authentication, segmentation, monitoring and owner contact registration.

One February recommendation mentions private APNs for telemetry. The separately existing August 2026 CERT follow-up shows why a private APN still needs tested isolation; neither source establishes that every private APN is unsafe. The warning is a record of advice issued, not evidence that recipients implemented it or that the measures reduced subsequent incidents.

## Key numbers

- Published 25 February 2025; no incident denominator, outage duration or recipient-compliance rate.

## Methods and limits

Aggregate official warning. Actor publicity is an assessed motive, not a named-group or Russian-state attribution. No implementation or remediation outcome measured.
