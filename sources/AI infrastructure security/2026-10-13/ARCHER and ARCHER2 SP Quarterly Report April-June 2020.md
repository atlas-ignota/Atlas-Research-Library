---
type: source
kind: report
title: "ARCHER and ARCHER2 SP Quarterly Report April – June 2020"
author: ["Simpson, Alan","Whiting, Anne","Clark, Paul","Turner, Andy","Dewar, Linda","Booth, Stephen","Beech-Brandt, Jo"]
issued: 2020-07-15
publisher: "EPCC, University of Edinburgh"
link: "https://www.archer2.ac.uk/about/reports/quarterly/2020/2020_Q2/SP_Report_2Q2020.pdf"
report-number: "Release 1.0"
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

# ARCHER and ARCHER2 SP Quarterly Report April – June 2020

**Provenance.** Operator quarterly report found by the HPC reader; parent read Appendix: ARCHER Major Incidents, p.19. Delegated reader checked the cover's authors and release date.

**Who is behind it.** ARCHER service operators and partners; operational report produced close to the incident. Service-availability and remediation account, not independent post-compromise survival telemetry.

## Facts

- Security incident dates are “11th – 21st May” (p.19). Original 2020 operator record; ten elapsed calendar days describe the incident/service outage, not alert-to-shutdown. ^f1
- Cray/HPE supplied a partner warning and operators decided to “take the ARCHER service offline” (same). Original response account; precise alert and enforcement times absent. ^f2

## Views

- Operators required credential changes, filesystem resets/scans, hardening and new monitoring before return (p.19). Their recovery criteria, not a measured proof that every foothold was removed. ^v1
