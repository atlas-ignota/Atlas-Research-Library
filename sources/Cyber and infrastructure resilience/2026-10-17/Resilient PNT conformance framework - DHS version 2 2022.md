---
type: "source"
kind: "report"
title: "Resilient Positioning, Navigation, and Timing (PNT) Conformance Framework"
author: ["U.S. Department of Homeland Security Science and Technology Directorate","Cybersecurity and Infrastructure Security Agency"]
issued: "2022-04-26"
publisher: "U.S. Department of Homeland Security"
link: "https://www.dhs.gov/sites/default/files/2022-05/22_0531_st_resilient_pnt_conformance_framework_v2.0.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid timing dependencies, spoofing and holdover"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "Version 2.0"
status: "unreviewed"
standing: "noncanonical"
---

# Resilient Positioning, Navigation, and Timing (PNT) Conformance Framework

**Provenance.** Read executive summary, scope, resilience-level definitions and architecture/evaluation discussion. Version 2.0's document date is April 26, 2022 in the changelog; the download path is May 2022.

**Who is behind it.** DHS S&T and CISA, developed with industry/federal partners and HSSEDI/MITRE contributors. Government equipment-resilience guidance intended to support sector standards and vendor evaluation, not a certification that deployed equipment has passed.

## Facts

- The framework aims to inform "voluntary standards" (executive summary, p.v). As of version 2.0; original scope statement. ^f1
- It excludes "downstream systems" consuming PNT solutions and does not specify sector accuracy/availability requirements (executive summary p.v; §2, p.2). Original scope; a conforming clock does not alone validate protection fed by it. ^f2
- Level 2 permits an output degraded by an "unbounded" amount; Level 3 permits only bounded degradation, while Level 4 requires no degradation and diverse source technologies (§5.3, pp.8–9). As of 2022; defined equipment behaviors under specified threats, not universal numerical performance guarantees. ^f3
- Its example of 1.8 μs accuracy, 99.9% availability and 80-second recovery is explicitly an illustrative communication format (§3.2, p.3). Original example, not required grid performance. ^f4

## Views

- DHS says critical-infrastructure applications will likely need at least Level 2, and recommends defense in depth and source diversity (§§5.4–5.5). A level alone still requires application-specific tolerances and threat definitions. ^v1

## Summary

The framework separates recovery from continued usable output. Level 1 requires recoverability after a threat, but may provide no usable solution during it. Level 2 adds source-compromise detection and automatic recovery with continued output, while accepting potentially unbounded degradation. Level 3 bounds degradation and isolates/cross-checks sources. Level 4 adds technological diversity to resist common-mode threats without degraded output.

This is useful for evaluating a substation clock's claimed resilience, but not sufficient to state how long a relay will operate correctly. The required timing error, allowable interruptions and attack duration must come from the application and its sector-specific assessment. Multiple satellite constellations can still share a jamming or spoofing failure mechanism.

The document also highlights that resilience depends on architecture and handling of corrupted inputs, not simply on adding another clock. Its scope stops before downstream protective relays, communication systems and control logic. Those require end-to-end tests beyond clock-level conformance.

## Key numbers

- Four cumulative resilience levels; illustrative performance numbers in §3.2 are not standards or test results.

## Methods and limits

Normative equipment behavior framework, reference architectures and evaluation guidance. No grid deployment survey, mandatory holdover hours or measured protection outcomes.
