---
type: "source"
kind: "paper"
title: "Toward Automatically Generating User-Specific Recovery Procedures After Windows Malware Infections"
author: ["Starink, Jerre","Xu, Cassie Wanjun","Continella, Andrea"]
issued: 2025-06-30
publisher: "2025 IEEE European Symposium on Security and Privacy Workshops (EuroS&amp;PW)"
link: "https://doi.org/10.1109/EuroSPW67616.2025.00011"
doi: "10.1109/eurospw67616.2025.00011"
original: "https://ris.utwente.nl/ws/portalfiles/portal/508771007/starink-malwareremediation-2025.pdf"
edition: "Accepted author version; publisher edition not compared"
venue: "2025 IEEE European Symposium on Security and Privacy Workshops (EuroS&PW); WoRMA"
accessed: 2026-10-16
license: "https://doi.org/10.15223/policy-029"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Malware cleanup tests and recurrence evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Toward Automatically Generating User-Specific Recovery Procedures After Windows Malware Infections

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://ris.utwente.nl/ws/portalfiles/portal/508771007/starink-malwareremediation-2025.pdf.

## Who is behind it
Twente/Delft researchers; NWO-funded. Prototype proponents evaluate their own design, not independent replication.

## Facts

- AV has already neutralized malware; method generates postmortem recovery of system changes, excludes encrypted/corrupted user files. Exact wording: "neutralized it" (§ 3, PDF p.2). As of 2025 author manuscript, malware collected 2020; original prototype assumptions ^f1
- Five-minute execution with Sysmon/Procmon creates evaluation ground truth; generated recovery does not use those logs as input. Exact wording: "ground truth traces" (§ 5.1, PDF p.4). As of 2025 author manuscript, malware collected 2020; malwarecollected2020; original experiment design ^f2

## Views

- Authors favor configurable sandboxes (§ 5.4). Weight: plausible mechanism, prototype-only evidence. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The prototype generates recovery procedures for Windows resources after malware has already been neutralized. Its scope is recovery of selected system changes, rather than initial detection, elimination of active malware or repair of corrupted user files. Independent instrumentation supplies comparison traces for evaluating generated procedures. That separation strengthens the evidence while preserving the limits of short sandbox runs, logging coverage and the selected malware population. The draft notes missed file changes and ambiguous headline framing; the import does not turn aggregate procedure scores into comprehensive cleanup guarantees. Suggested improvements to the sandbox remain proposals. No repeated-reboot or longitudinal experiment establishes that the resulting machine stays free of dormant or returning malware.

## Key numbers

- Five-minute sandbox runs with separate Sysmon/Procmon ground-truth traces (§ 5.1, PDFp.4). No long-term or repeated-reboot eradication rate is established.

## Methods and limits
File/Registry scope; expiring logs, evasion and timeout omissions (§ 6). No longitudinal recurrence or repeated-reboot eradication test reported.
