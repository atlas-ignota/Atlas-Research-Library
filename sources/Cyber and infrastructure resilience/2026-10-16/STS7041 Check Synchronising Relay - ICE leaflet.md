---
type: "source"
kind: "report"
title: "STS7041: Check Synchronising Relay"
author: ["ICE SAS"]
publisher: "ICE SAS"
link: "https://icelec.com/wp-content/uploads/documentations/7000_CEE/PC-FA_STS7041_FA850.pdf"
report-number: "FA850B"
accessed: "2026-10-16"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Supply and qualification of independent grid protection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# STS7041: Check Synchronising Relay

**Provenance.** Read the complete bilingual six-page manufacturer leaflet, linked by the current STS7041 catalogue. No issue date shown; code FA850B. Extracted text d6c5571a312ba4ea.txt.

**Who is behind it.** French protection-equipment vendor ICE SAS. Primary description of its design, with promotional reliability claims; no independent cyber-independence test.

## Facts
- Its stated architecture includes "analogue and numerical systems" (p. 1, General). Original manufacturer description; accessed 2026-10-16. ^f1
- Phase comparison feeds a logic circuit, and "The setting is achieved by means of a switch" (p. 2, Angular difference). Voltage and frequency limits also use physical switches. Original design description, same access date. ^f2
- A separate path "directly blocks any output" above approximately 90 degrees (p. 2). Original manufacturer description, same access date. ^f3

## Views
- Library inference: this is a useful second static synchronism-check lead alongside ABB, but the leaflet does not establish that its numerical logic has no stored program or firmware. ^v1

## Summary
The relay supervises the absolute voltage, voltage difference, angle difference and frequency difference between two sources before allowing breaker closure. It describes an analog phase signal and comparator rather than merely advertising a protection function in a general-purpose digital platform. Its switches set the permitted measurement windows. This is evidence about mechanisms, not a bill-of-materials certification.

The supplier's current page calls it a low-burden static relay and links this leaflet, while the installation manual requires an account. The leaflet's explicit numerical-systems wording prevents a confident software-free classification. A supplier declaration and internal design examination are needed before accepting it for the mandate.

## Key numbers
- Approximate 90-degree independent blocking threshold: p. 2, corroborated in prose rather than a flattened table.
- No price, lead time, production rate or lifecycle endpoint.

## Methods and limits
Read functional prose and diagram captions. Did not qualify the complete closing circuit, obtain an exact configuration, or inspect internal electronics. No nuclear Class 1E status is inferred merely from family membership.
