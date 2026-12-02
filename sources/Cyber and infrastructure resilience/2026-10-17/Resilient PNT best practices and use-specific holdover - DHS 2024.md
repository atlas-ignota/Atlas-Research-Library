---
type: "source"
kind: "report"
title: "Best Practices for Resilient PNT Supporting Critical Infrastructure"
author: ["U.S. Department of Homeland Security Science and Technology Directorate","Cybersecurity and Infrastructure Security Agency"]
issued: "2024"
publisher: "U.S. Department of Homeland Security"
link: "https://www.dhs.gov/sites/default/files/2025-02/25_0220_st_pnt_best_practices_ci.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid timing dependencies, spoofing and holdover"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Best Practices for Resilient PNT Supporting Critical Infrastructure

**Provenance.** Read frontmatter and targeted organizational/acquisition practices, particularly BP.OP.13–14 and BP.AS.03. The document says September 2024; the official file was released under a February 2025 path. Neither upload nor access date replaces the document's date.

**Who is behind it.** DHS S&T/CISA with HSSEDI, operated by MITRE; agency and contractor contributors are acknowledged. Practical cross-sector recommendations rather than binding electrical-protection specifications.

## Facts

- BP.OP.13 calls performance parameters "specific to each use case" (p.11). As of September 2024 document; original guidance covering relative/absolute accuracy, continuity, availability and integrity. ^f1
- Its timing example calls for holdover lasting until "proper external conditioning can be restored" (BP.OP.13, p.11). Original recommendation, with no fixed number of hours for all critical infrastructure. ^f2
- BP.AS.03 tells buyers to maintain continuity for the "necessary duration for your use case" during loss, degradation or manipulation (p.13). Original acquisition guidance, not a statement that suitable equipment is installed. ^f3

## Views

- DHS recommends choosing backup/holdover from risk tolerance, required performance, expected adversity and recovery time, then testing the equipment and its handling of invalid inputs. Relative/local timing may suffice where UTC is not actually required (organizational practices and acquisition section). ^v1

## Summary

This guide is useful for converting a generic backup recommendation into a reviewable requirement. It asks an operator to identify what the application needs, how timing fails, how long disruption may last and how recovery will occur. The result can specify a valid error envelope and continuity/recovery behavior rather than merely requiring another GPS receiver.

The holdover guidance is deliberately conditional on the use case. An example elsewhere discusses a local clock if interference could reliably be removed within three days; that is an assumption in an illustration, not an observed electric-sector capability or a federal three-day mandate. Procurement and acceptance must also address detection and rejection of invalid source data, not simply total loss of the input.

This document does not identify installed utility equipment or establish whether a particular line relay will trip, block or use another mode. It supplies a process for defining and checking those requirements.

## Key numbers

- No universal holdover duration. The three-day scenario in BP.OP.07 is conditional guidance, not an endurance test or a sector-wide requirement.

## Methods and limits

Cross-sector best practices with examples and references; no grid-specific field trial or representative installed-backup inventory. Selected sections read, not every practice independently assessed.
