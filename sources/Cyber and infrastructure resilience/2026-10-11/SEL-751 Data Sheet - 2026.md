---
type: source
kind: report
title: "SEL-751 Data Sheet"
author: ["Schweitzer Engineering Laboratories"]
issued: 2026-03-27
publisher: "Schweitzer Engineering Laboratories"
link: "https://selinc.com/api/download/10734"
report-number: "Date Code 20260327"
accessed: 2026-10-11
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Aurora vulnerability mitigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SEL-751 Data Sheet

**Provenance.** Current 44-page manufacturer datasheet, found while checking Aurora hardware availability. Read feature/options tables, Aurora section and settings-group description.

**Who is behind it.** SEL sells the relay and configuration software. Authoritative specification, not independent cyber resilience evidence.

## Facts
- Datasheet explicitly offers "Protection for Aurora Vulnerability Mitigation" (p. 11). Original specification, 2026-03-27; fast frequency-change protection requires a voltage-equipped configuration. ^f1
- Protection is programmable: "Switching setting groups switches logic and relay element settings." (p. 24). Original specification, same date; software and command interfaces can configure logic/settings. ^f2

## Views
- SEL presents integrated protection, control and communications as benefits; that product goal differs from immutability. The latter distinction is Library interpretation. ^v1
