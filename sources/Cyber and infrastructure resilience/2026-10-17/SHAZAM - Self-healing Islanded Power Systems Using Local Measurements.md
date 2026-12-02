---
type: source
kind: report
title: "Self-healing, self-assembling islanded power systems using only local measurements"
author: ["Ropp, Michael E.", "Lavrova, Olga", "Reno, Matthew J.", "Silva, Elijah", "Densel, McKendree A.", "Kassabian, Lara N.", "Biswal, Milan", "Ramoko, Ada", "Ranade, Satish J."]
issued: 2023-09
publisher: "Sandia National Laboratories"
link: "https://energy.sandia.gov/download/80206/"
report-number: "SAND2023-09936R"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Self-healing, self-assembling islanded power systems using only local measurements

## Provenance

Original Sandia report, found through communications-free restoration searches and confirmed in its [reports index](https://energy.sandia.gov/programs/electric-grid/resilient-energy-and-distributed-systems-integration/reports/). Read executive summary, §§1–3 design, §5.5 limitations and §10 future work; skimmed selected demonstrations. Printed pages below. No DOI identified. Full text: SHAZAM - Self-healing Islanded Power Systems Using Local Measurements - Full text.

## Who is behind it

Sandia and New Mexico State University researchers; Sandia LDRD-funded SHAZAM project. Developer-led modeling study, with utility advice; not deployment certification.

## Facts

- SHAZAM's agents use "local measurements only" (abstract, p.3): frequency/voltage-based load management, local fault detection and boundary synchronization (pp.17–20). Original September 2023 design. ^f1
- Rejoining two energized regions uses "sync check"; random/tagged closing delays prevent neighboring breakers from accidentally connecting asynchronous islands (p.20). Original design, September 2023. ^f2
- The reported feeder demonstrations use "PSCAD modeling demonstrations" (p.33), not field restoration. Original September 2023 methods. ^f3
- Inverter current-limiter behavior can create measurement errors and change protection performance (pp.18, 102): "critically dependent" (p.102). Original observed/modeling limitation, September 2023. ^f4

## Views

- Authors propose this architecture as a standalone option or backup to communications-based control (p.16). They call for more inverter models and mixed rotating-generation studies (pp.101–103), not a general grid guarantee. ^v1

## Summary

SHAZAM removes inter-agent data sharing, but retains trusted local sensing, inverter behavior and switching logic. Frequency droop indicates source loading until severe current limiting requires undervoltage logic. Prioritized loads shed and reconnect locally; boundary relays coordinate electrically and through closing timers. The study also addresses accidental loops and conductor overloads. Its limits include dependence on inverter-specific current limiters, uncertain scaling of frequency-comparison methods, and unfinished treatment of mixed rotating generation. These are component/control-design results, not proof of restoration through persistent malicious local control.

## Key numbers

IEEE 13-bus feeder with three grid-forming inverter models (§3.2, pp.23–24, 33). No tested minimum trusted-device count.

## Methods and limits

Transient simulations; load data support the loop-detection analysis. Numerical result tables were not independently checked against rendered rows and are not quoted. No hostile-controller or utility-wide restoration experiment read.
