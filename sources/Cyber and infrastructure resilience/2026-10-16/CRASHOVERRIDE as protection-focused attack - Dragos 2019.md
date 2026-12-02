---
type: source
kind: report
title: "CRASHOVERRIDE: Reassessing the 2016 Ukraine Electric Power Event as a Protection-Focused Attack"
author: ["Slowik, Joe"]
issued: 2019-08-15
publisher: "Dragos"
link: "https://pylos.co/wp-content/uploads/2021/02/crashoverride.pdf"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CRASHOVERRIDE: Reassessing the 2016 Ukraine Electric Power Event as a Protection-Focused Attack

**Provenance.** Author-hosted copy read, pp. 3–14; original link dead. Distinct from Anatomy of an Attack.

**Who is behind it.** Dragos analyst with nonpublic artifacts and technical advice acknowledged from SEL/ORNL; commercial OT-security perspective.

## Facts

- Reconstructs a module targeting four SIPROTEC relays, but byte-order handling made its implemented denial of service "inert" (pp. 5/11). Original2019 artifact analysis of 2016 malware; not successful observed protection disablement. ^f1

## Views

- Slowik infers intended unprotected restoration and possible physical damage, but says "it is not clear that such an attack would be successful" (p. 12), given redundant and physical protection. ^v1

## Summary

The report interprets breaker operations, loss of view/control and attempted protective-relay denial of service as a coordinated damage pathway. Crucially, the actual relay module did not work as intended because destination addresses were interpreted backwards. Even a corrected module need not defeat all remaining protection. The destructive objective is reconstruction, not observed equipment destruction.

## Methods and limits

Malware/incident artifacts, partly nonpublic; no independent field replication. Electrical protection relays are not process-plant SIS. No AI involvement established.
