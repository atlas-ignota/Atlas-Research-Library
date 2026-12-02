---
type: "source"
kind: "report"
title: "Unwrapping the Chrysalis"
author: ["Bond, Mike","Cvrček, Daniel","Murdoch, Steven J."]
issued: 2004
publisher: "Computer Laboratory, University of Cambridge"
link: "https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-592.html"
doi: "10.48456/TR-592"
report-number: "UCAM-CL-TR-592"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition: "June 2004 technical report, 15 pages"
reviewed-url: "https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-592.pdf"
---

# Unwrapping the Chrysalis

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Original Cambridge report; complete extracted text read. Screenshot verification unavailable.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-592.pdf>). Bibliographic helper date: 2004; the supplied draft used 2004-06. Reviewed edition: June 2004 technical report, 15 pages.

## Who is behind it
Computer Laboratory researchers reporting their own reverse engineering, not independent replication. No funding or vendor commission stated.

## Facts
- In November 2003, researchers recovered "an application key in the clear!" from the tested Luna CA³ (§5.4, p. 14). As of 2026-10-15 reading; original source account. ^c2i1209-58-f1
- The June 2004 report says Security Officer authorization "remains an integral part" of the procedure (§7, p. 15). As of 2026-10-15 reading; original source account. ^c2i1209-58-f2
- Their retrospective effort estimate totals "Seven months"; physical disassembly took under one day (§6, Table 2, pp. 14–15). As of 2026-10-15 reading; original source account. ^c2i1209-58-f3

## Summary and methods
Hardware examination and software analysis culminated in verified key recovery. This single historical product study tests a privileged-role custody boundary, not outsider access. Estimated research effort is not repeat-extraction latency or a general attack-cost distribution. It establishes neither current-product insecurity nor AI-weight protection.

## Views
The authors present the work as a hardware-lock-in cost benchmark (§7). One team's estimate supports a case study, not representative certification failure rates. ^c2i1209-58-v1

## Summary

Cambridge researchers reverse-engineered the historical LunaCA3 hardware security module and recovered private key material through its cloning interface. Their work required Security Officer authorization, placing the result inside a privileged custody boundary. The estimated research effort was seven months, although physical disassembly took less than a day. It is a useful case study in hidden recovery authority and hardware lock-in, without establishing failure rates for modern HSMs or AI-weight protection.

## Key numbers

- Seven months estimated total research effort; physicaldisassembly<1 day (§6 Table 2).

## Methods and limits

Hardware examination and software analysis culminated in verified key recovery. This single historical product study tests a privileged-role custody boundary, not outsider access. Estimated research effort is not repeat-extraction latency or a general attack-cost distribution. It establishes neither current-product insecurity nor AI-weight protection.

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §5.4 p. 14 and §7 p. 15. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

