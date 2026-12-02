---
type: source
kind: post
title: "Cyberattack against Supercomputers"
author: ["Jülich Supercomputing Centre"]
issued: 2020-06-24
publisher: "Forschungszentrum Jülich"
link: "https://www.fz-juelich.de/en/nic/news/announcements/2020/2020-06-cyberattack-e"
report-number: "JSC News No. 273"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cyberattack against Supercomputers

**Provenance.** Original operator account, found in the European HPC incident search; parent read the complete short announcement. The page identifies JSC News No.273, June 24, 2020.

**Who is behind it.** JSC's affected systems operator. Direct institutional account without raw logs or independent forensic confirmation; careful negative claims.

## Facts

- A partner tip-off and analysis identified compromise on May 11, 2020; “As an immediate measure, JSC stopped access to the systems” (opening paragraph). Original account; elapsed minutes from alert to restriction unstated. ^f1
- JUWELS/JURECA user operation reopened June 4: “On 4 June” (reopening paragraph). Original timeline; the derived 24 calendar days are service-restoration downtime, not containment latency. ^f2
- The investigation found no indication the “compute capacity of JSC’s systems had been abused” (analysis paragraph). Original operator finding; no indication is weaker than proof of absence. ^f3

## Views

- JSC treats stored user SSH keys as potentially compromised and requires revocation/new credentials (analysis/reopening). Incident-specific risk judgment rather than measured survival under revocation. ^v1
