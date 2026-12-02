---
type: source
kind: standard
title: "CIP-105-1 — Cyber Security — System Protection (Informal Draft 1)"
author: ["North American Electric Reliability Corporation"]
issued: 2026-07-08
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/projects/2023-09/informal-posting-2/project-2023-09_cip-105-1_clean_070726.pdf"
accessed: 2026-10-16
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power cloud services and shared responsibility"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CIP-105-1 — Cyber Security — System Protection (Informal Draft 1)

**Provenance.** Read July clean draft definitions, applicability and R1–R8; compared access controls with its separately linked technical rationale, especially rationale pp. 7–9. Requirements and nonexclusive evidence examples remain distinct. Official PDF retrieved; full republication permission was not established.

**Who is behind it.** Project 2023-09 drafting team. This is proposed wording, not an approved requirement or demonstration of protection.

## Facts

- R2.4 requires controls "to isolate or contain Cyber Security Zones" while being sensitive to BES operational needs (TableR2, p. 10). As of July 2026; original draft. ^f1
- R2.3 requires methods addressing loss/denial of availability when accessing zones/conduits; evidence examples include "redundancy and fail over" and business-continuity documentation (TableR2, p. 10). As of July 2026; original draft. The example is not a mandatory local-fallback design. ^f2
- R2.5 gives conduits the protection of the "highest impact level" of connected applicable systems; R2.6/R1.5 require periodic control testing based on impact (pp. 8,10–11). As of July 2026; original draft. No fixed test interval is stated in those parts. ^f3

## Views

- The team proposes logical zones/conduits rather than physical-location/network-topology boundaries, plus access authorization/authentication, hardening/shared-resource controls, vulnerability management, malicious-code controls and event monitoring (R1–R8, pp. 7–21). ^v1
- The technical rationale explains R2.4 as rapid isolation/severing of conduits without unnecessary operational disruption (rationale p. 8). This is a stated objective; no separate engineering proof that protection/operation survives disconnection accompanies it. ^v2

## Summary

R3.3 also addresses access availability for services/systems. R5.2 addresses contention and exploitation of shared resources, which matters in hosted environments. R6 includes discovery, prioritization and mitigation planning; it should not be described as wholly omitting vulnerability remediation merely because one commenter focuses on R6.1.

Those protections do not by themselves establish hostile-provider survivability. The availability parts concern reaching services, not guaranteed continuation of the BCSS's physical function. OSSS classifies services capable of recovery but creates no obligation to maintain independent recovery. Isolation can contain a threat while leaving the grid unable to operate. No read requirement specifies a physically independent protective layer, utility-controlled command inhibit, trusted offline recovery root or endurance/restoration benchmark. These are findings about this posted document; the plan lists future CIP-109 and other standards, so they are not a claim about the completed intended suite.

## Key numbers

- R1–R8 cover eight protection domains; periodic tests inR1.5/R2.6 are impact-dependent without a numeric ceiling (pp. 8,10–11).

## Methods and limits

Read requirement columns separately from Measures; the draft says evidence examples are nonexclusive. Browser PDF page rendering was requested for p. 10 and PDF text/row labels compared; no numeric table alignment is used. Low-impact applicability remains internally unsettled: exemption4.2.3.7 and section4.3/table scope do not form a clear low-impact floor, as Evergy also notes (comments p. 266). No test of actual cloud isolation or continued operation was performed.
