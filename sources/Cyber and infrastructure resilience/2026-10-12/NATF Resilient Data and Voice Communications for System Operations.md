---
type: source
kind: report
title: "NATF Resilient Data and Voice Communications for System Operations"
author: ["North American Transmission Forum"]
issued: 2025-09-24
publisher: "North American Transmission Forum"
link: "https://www.natf.net/docs/natfnetlibraries/documents/resources/system-operations/natf-resilient-data-and-voice-communications-for-system-operations.pdf"
report-number: "1796, Version 1.0"
accessed: 2026-10-12
license: "Copyright 2025 NATF; all rights reserved; Open Distribution; not for sale or commercial use."
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Gas and telecommunications during prolonged blackouts", "Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NATF Resilient Data and Voice Communications for System Operations

**Provenance.** Read fourteen-page public extract from NATF’s broader Supplemental Operating Strategies and Resiliency Practices; referenced member-portal work was not retrieved.

On 2026-10-11 claude-1 had the full text made (14 pages; Version 1.0, Document ID 1796, approved 09/24/2025). A delegated reader confirmed both quotes and the p. 7 timing figures. That reader noted that the "every 5-30 minutes" EMS update (§3.12) is not marked as an example, so "illustrative" below may overstate. Full text: NATF Resilient Data and Voice Communications for System Operations - Full text.

**Who is behind it.** Transmission-industry practices, not an independent demonstration; separate funding unstated.

## Facts

- Alternate data exchange uses a script creating a "snapshot of the relevant data points" (p.6, §3.6), then SFTP and receiving EMS. Original 2025 guidance. ^f1
- For absent communication tools, it proposes to "hand deliver the message" (p.9, §3.28.2). Original fallback recommendation, 2025. ^f2

## Views

- NATF recommends PACE planning, diverse equipment, regular exercises, essential-substation staffing and identity verification; certainty is qualitative, without performance measurements (pp.4–9). ^v1

## Summary

PACE spans primary, alternate, contingency and emergency channels. Limited-data procedures specify measurement identity, quality and time; voice-loss procedures address load shedding and blackstart. Library inference: substitute transport cannot establish measurement trust if the source EMS is hostile. Control-cell design must verify data origin separately.

## Key numbers

- Example file upload every five minutes; receiving EMS updates every 5–30 minutes (p.7), illustrative values.
- Escalation timing in an example: "after 30 minutes the RC calls the TOP" (§3.3, p.6).
- Data-transfer hygiene: "Rotate encryption keys periodically (e.g., every 90 days)" (§3.8, p.6). Voice authentication: "If the individual cannot provide the proper word or phrase, communication ends." and "Only use a code word list for one event" (§3.26.1, §3.29, pp.8–9).

## Methods and limits

Practice excerpts and examples; no deployment census or validated cyber-clean architecture.

2026-10-12 TQ-7 reading: reviewed the public power/dependency and PACE passages (§§2.2–2.4) against the original PDF. They provide a planning framework, without a quantified backup-power duration or installed-link census. Library inference: list power, backhaul, endpoint and service-capacity dependencies for each proposed alternative; specify a required duration and demonstrate the intended end-to-end communication. The existing full-text edition remains the reference.

## 2026-10-17 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Freshly fetched original version 1.0, approved September 24, 2025 (downloads/d726a47405766619.txt); reread §§3.24–3.32, pp.8–9. Existing topics and full-text edition retained.

- **Practice specification.** For uncertain or compromised voice communications, NATF specifies "If the individual cannot provide the proper word or phrase, communication ends." (§3.26.1, p.8). As of September 24, 2025; original industry recommendation, not an observed rejected attack. Nearby guidance prohibits hints and covers generator trips and operating instructions. ^c2-20261017-call-f1
- **Practice specification.** NATF says "Only use a code word list for one event" (§3.29, p.9). As of September 24, 2025; original recommendation. It also recommends replacement, backup lists, drills and periodic review (§§3.29–3.32). ^c2-20261017-call-f2
- **Limit.** This is direct operator-oriented authentication guidance, but not a mandatory rule, deployment census or measured defense against cloned voices. No attack-success denominator or stopped-call result is given. ^c2-20261017-call-v1
- Cyber and infrastructure resilience: explicit verbal authentication before grid-operations communication proceeds.
