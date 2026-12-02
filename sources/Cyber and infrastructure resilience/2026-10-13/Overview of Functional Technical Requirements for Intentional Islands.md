---
type: source
kind: report
title: "Overview of Functional Technical Requirements for Intentional Islands"
author: ["Narang, David", "Gonzalez, Sigifredo", "Ingram, Michael", "Ropp, Michael"]
issued: 2022-12-01
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "http://dx.doi.org/10.2172/1906853"
doi: "10.2172/1906853"
report-number: "NREL/TP-5D00-83301"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: report
oa-url: "https://www.osti.gov/biblio/1906853"
oa-version: "submittedVersion"
bib-checked: 2026-10-13
full-text-checked: 2026-10-13
---

# Overview of Functional Technical Requirements for Intentional Islands

**Provenance.** Read December 2022 report's configuration/operational sections and bibliographic record. DOI recorded; Codex cannot run bib.

**Who is behind it.** NREL/Sandia engineers, funded by DOE SETO award 34808; technical interpretation, not normative IEEE text.

## Facts

- Four operating stages include "transition to islanded operation" and "transition to parallel operation" (§4 p.11). Original explanatory framework, 2022. ^f1
- Blackstart is "not discussed in detail" in the surveyed standards (§4 footnote 13 p.11). Original assessment, December 2022. ^f2

- Unintentional-island safety response is "within 2 seconds" (§4.1 p.12). Repeats IEEE 1547-2018; normative standard not directly read. As of 2022. ^f3

## Views

- Authors interpret certain DER requirements as applying during both parallel and island operation, acknowledging competing scope interpretations (§4.3 pp.13–14). ^v1

## Summary

Generation/load balance must survive separation, island operation and reconnection. Scheduled separation differs from responding to abnormal conditions. Island settings and synchronism requirements require coordination; ordinary anti-islanding is not a complete resilience design.

## Key numbers

Four stages and 2-second safety response above; neither bounds outage duration.

## Methods and limits

Standards primer; no field-performance or adversarial experiment. Bulk-system islands cross distribution/transmission boundaries (§1.3 p.5).
