---
type: source
kind: report
title: "Considerations for Critical Infrastructure Operators Working With Third-Party ICS Integrators"
author: ["Federal Bureau of Investigation","Cybersecurity and Infrastructure Security Agency"]
issued: 2026-09-23
publisher: "FBI / CISA"
link: "https://www.ic3.gov/CSA/2026/260923.pdf"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Considerations for Critical Infrastructure Operators Working With Third-Party ICS Integrators

**Provenance.** Official four-page joint fact sheet, found and fetched by the parallel incident reader; primary agent read the full extracted document. Found through CISA third-party incident searches. FBI CISA ICS integrators 2026 - Utility contractor compromise and approval guidance - Full text

**Who is behind it.** FBI technical analysis and joint FBI/CISA operational guidance. The breached company and customers are unnamed, limiting independent corroboration and footprint assessment. Government findings and recommendations are separated below.

## Facts

- FBI says foreign actors accessed a US automation/integration company during March–April 2025; it provided SCADA programming and other services to power utilities and transportation entities (p.2). Exact service: "SCADA programming". Original FBI investigation summary, published 2026-09-23. ^f1
- Actors created nine ZIP archives containing "approximately 800 files" for presumed exfiltration, including customer SCADA information, device details and schematics (p.2). Original FBI finding, 2026-09-23; presumed exfiltration is qualified, and files are not customer counts. ^f2
- The introduction lists "daily operational control" among services integrators may offer (p.1). Original general description, 2026-09-23; it does not assign this privilege to the breached company. ^f3

## Views

- The agencies recommend on-demand access so "operators have to proactively allow remote access" (p.3), plus monitored routes, contractual access/change provisions, offline software backups and practiced manual operations. This is recommended approval, not evidence it was implemented by the victim. ^v1

## Summary

The incident documents compromise of a shared industrial-service organization and preparation of sensitive customer material for removal. The document warns that an integrator's remote path could permit a later pivot and control takeover. It does not report that such a pivot, setpoint change, firmware write or protection change actually occurred.

The questions posed to operators go beyond confidentiality: can the utility operate independently if the integrator is compromised, and can local engineering reduce dependence? These are guidance objectives, not measured customer outcomes.

## Key numbers

- March–April 2025 access; nine archives/about 800 files (p.2, f1–f2).
- Published September 23, 2026; neither customer count nor connected capacity disclosed.

## Methods and limits

An anonymized investigation summary without raw forensic evidence, named software or installed privilege/approval details. No incident-specific AI use claimed.
