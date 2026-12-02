---
type: source
kind: standard
title: "DI-NUSU-82341: Verification Test Plan"
author: ["Defense Threat Reduction Agency"]
issued: 2021-03-31
publisher: "U.S. Department of Defense"
link: "https://quicksearch.dla.mil/qsDocDetails.aspx?ident_number=284360"
report-number: "DI-NUSU-82341"
accessed: 2026-10-14
license: "DISTRIBUTION STATEMENT A. Approved for public release."
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["HEMP hardening standards, decay and cost"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DI-NUSU-82341: Verification Test Plan

**Provenance.** DoD data-item description specifying HEMP verification-test-plan deliverables. Found while investigating what shelter awards include, then read in the official six-page base PDF and the official 2026 validation notice. Versions: base approved 2021-03-31; administrative Notice 1 dated 2021-07-26 (not downloaded); validation Notice 2 dated 2026-08-31 (read). Official base [download route](https://quicksearch.dla.mil/WMX/Default.aspx?token=5771566); validation [download route](https://quicksearch.dla.mil/WMX/Default.aspx?token=5802815).

**Who is behind it.** DTRA is both preparing activity and approval authority, per the ASSIST record. It defines acquisition documentation rather than estimating prices or evaluating a vendor. Its statement about the usual allocation of verification work is authoritative procurement guidance, not proof of the contents of every construction contract.

## Facts

- The description covers both fixed and transportable systems: "This DID applies to fixed facilities" and "to transportable systems" (Use/Relationship, p. 1); it names MIL-STD-188-125-1A and -125-2. As of the 2021 base document; original DoD guidance. ^f1
- Verification is a later stage: "after the construction and acceptance testing are complete" (Use/Relationship, p. 1), with equipment installed and functioning. As of the 2021 text; original guidance. ^f2
- Construction price need not include verification: "Verification is normally a Government-conducted test and is not part of a facility construction contract." (Use/Relationship, p. 1). As of the 2021 text; original guidance, describing the normal arrangement. ^f3
- The plan distinguishes "Pulsed current injection (PCI) test procedures", "Continuous wave immersion (CWI) test procedures" and "Threat-level illumination (TLI) test procedures" (§3, p. 2). For transportable systems, the plan must explain whether TLI replaces CWI or the reverse (§3.3, pp. 2–3). As of the 2021 text; original guidance. ^f4
- Notice 2 says the document "has been reviewed and determined to be valid for use in acquisition." (one-page validation notice dated 31-Aug-2026). As of that notice; original DoD statement. ^f5

## Views

- DoD's purpose is to demonstrate that installed protection provides required hardness and determine whether simulated HEMP causes mission-aborting damage or upset (Use/Relationship, p. 1). This is a requirement's rationale, not a measured success rate. ^v1

## Summary

The price question needs at least three stages: building the protective enclosure, accepting the installed protection, and verifying the working mission system. This official data-item description makes that distinction explicit. It says verification normally follows construction and acceptance, after equipment is installed and functioning; normally government conducts it, and it is outside a facility construction contract. A public award for a HEMP shelter therefore cannot automatically be treated as the complete qualified-system cost.

The required plan also shows why a generic decibel test does not establish complete verification. PCI, CWI and, where applicable, TLI have separate procedures, test points, instrumentation and pass/fail evaluation. Transportable-system plans identify which radiated approach will be used and explain the choice. Documentation includes topology, protective devices, system operating states, limitations, deviations, calibrated equipment, functional monitoring and data management. Earlier verification evidence may be attached rather than reproduced.

This document does not provide test prices, procurement quantities or a seven-year maintenance interval. The base text is from 2021; ASSIST lists an intervening administrative notice that was not read, and the 2026 notice validates the document. The cost-stage distinction is also consistent with the already-held 1999 Part 2 standard's §§4.4.2–4.4.3, read in this session.

## Key numbers

- Six pages in the base document; one page in Notice 2, per ASSIST and retrieved PDFs.
- Three named test-plan portions, with TLI conditional on applicability: fact f4.
- No dollar price or periodic-test interval is specified.

## Methods and limits

- Read the complete base PDF and Notice 2; did not read Notice 1 or any facility-specific plan/certification package.
- This is acquisition documentation guidance. The word "normally" allows contract-specific exceptions; it cannot establish whether a particular award includes operational verification.
