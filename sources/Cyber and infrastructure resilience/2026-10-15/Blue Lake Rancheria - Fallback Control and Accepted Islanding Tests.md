---
type: source
kind: report
title: "Demonstrating a Secure, Reliable, Low-Carbon Community Microgrid at the Blue Lake Rancheria"
author: ["Carter, David", "Zoellick, Jim", "Marshall, Marc", "Chapman, Greg", "Lehman, Peter", "Saucedo, Doug", "Chamberlin, Charles", "Shoemaker, Steve", "Ganion, Jana", "Singh, Pramod"]
issued: 2019-01
publisher: "California Energy Commission"
link: "https://www.energy.ca.gov/sites/default/files/2021-05/CEC-500-2019-011.pdf"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Blue Lake Rancheria - Fallback Control and Accepted Islanding Tests.md"
report-number: "CEC-500-2019-011"
---

# Demonstrating a Secure, Reliable, Low-Carbon Community Microgrid at the Blue Lake Rancheria

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: CEC-500-2019-011; scoped commissioning/reliability reading. Printed-page citations.

The importer checked facts f1 and f2 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://www.energy.ca.gov/sites/default/files/2021-05/CEC-500-2019-011.pdf).

## Who is behind it
SERC-led implementers with hands-on engineering expertise and replication incentives; CEC-sponsored, not independent auditors.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- March 30, 2017 transition tests "failed"; after revisions, July 25 tests succeeded. PG&E issued July 28 permission using submitted logs, without requiring re-witnessing (pp.72,75–76). Source as of 2019-01. ^f1
- Relay fallback revokes management-controller authority after 15 seconds de-energized; SERC observed it in a "small number of tests" (p.84). Source as of 2019-01. ^f2
- Four unplanned outages, July 2017–March 2018, produced 15–79-minute islands. Diesel-backed islanding required "No operator intervention"; none triggered automatic low-inertia islanding (pp.105,107). Source as of 2019-01. ^f3
- The longest load-reduced low-inertia commissioning test lasted "1 hour 20 minutes", maintaining reported voltage/frequency limits (p.101). Source as of 2019-01. ^f4

## Views
Developers advocate protection relays above advanced controllers (p.151), not demonstrated resistance to hostile control. ^v1

## Summary
The commissioning history links controller design, observed tests and permission to operate. Protection-relay fallback could remove the management controller's authority, but its validation sample was small. Later real outages exercised diesel-backed islanding, not every automatic low-inertia mode. The report is useful for distinguishing accepted transitions, field operation and longer-duration modeled resilience.

## Key numbers and locations
- 15-second fallback; four unplanned outages yielding 15–79-minute islands; longest reported low-inertia commissioning run 1 h 20 min (pp.84, 101, 105, 107; f 2–f 4).

## Methods and limits
Single-site hardware-in-the-loop tests, onsite observations and logged traces. Raw historian data before July 5, 2017 were lost (p.82). Prolonged disaster operation was modeled, not observed (pp.120–121); no independent cybersecurity assurance (p.23).

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f2 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
