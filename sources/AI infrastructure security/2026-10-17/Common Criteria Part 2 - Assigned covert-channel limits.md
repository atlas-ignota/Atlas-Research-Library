---
type: "source"
kind: "standard"
title: "Common Criteria for Information Technology Security Evaluation, Part 2: Security functional requirements, Version 2.3"
author: ["Common Criteria Maintenance Board"]
issued: "2005-08"
publisher: "Common Criteria Recognition Arrangement"
link: "https://www.commoncriteriaportal.org/files/ccfiles/ccpart2v2.3.pdf"
report-number: "CCMB-2005-08-002"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Common Criteria for Information Technology Security Evaluation, Part 2: Security functional requirements, Version 2.3

**Provenance.** Official PDF; targeted FDP_IFF reading, followed by the same family in the April 2017 v3.1 Revision 5 edition. Other edition: [CCMB-2017-04-002](https://www.commoncriteriaportal.org/files/ccfiles/CCPART2V3.1R5.pdf), titled Security functional components. Both belong to this work.

**Who is behind it.** Intergovernmental evaluation framework; functional components are selections for protection profiles/security targets, not universal product claims.

## Facts

- FDP_IFF.3.1 leaves the leakage limit as "[assignment: maximum capacity]" (v2.3 and v3.1 R5, §11.6). Original requirements, 2005/2017; no prescribed bits/second value. ^f1
- FDP_IFF.5.1 instead requires "no illicit information flows exist"; FDP_IFF.4 combines prevention of selected types with limits, and FDP_IFF.6 monitors flows above assigned capacity (§FDP_IFF, both editions). Original component alternatives, 2005/2017. ^f2

## Views

- The framework treats illicit-flow controls as requiring special functions because they circumvent ordinary information-flow policy (FDP_IFF family behaviour). Normative design rationale; no confidence estimate. ^v1

## Summary

The functional framework offers limiting, partial elimination, total elimination and monitoring. A certification's actual threshold therefore depends on the selected component and completed assignments. The later edition retains the relevant functional alternatives.

## Key numbers

No universal numerical capacity or short-message latency/fidelity target found in FDP_IFF.

## Methods and limits

Targeted normative reading, not product measurement or a survey of every edition.
