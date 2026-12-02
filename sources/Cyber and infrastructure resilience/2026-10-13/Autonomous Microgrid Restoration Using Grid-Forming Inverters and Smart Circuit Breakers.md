---
type: source
kind: paper
title: "Autonomous Microgrid Restoration Using Grid-Forming Inverters and Smart Circuit Breakers"
author: ["Banerjee, Abhishek", "Pandey, Amit", "Pailla, Uttam Reddy", "Seo, Gab-Su", "Shekhar, Shashank", "Jain, Himanshu", "Lin, Yashen", "Wu, Xiaofan", "Bamberger, Joachim", "Muenz, Ulrich"]
issued: 2022-07-17
publisher: "2022 IEEE Power & Energy Society General Meeting (PESGM)"
link: "http://dx.doi.org/10.1109/PESGM48719.2022.9916679"
doi: "10.1109/pesgm48719.2022.9916679"
report-number: "NREL/CP-5D00-78457 (preprint); NREL/CP-5D00-84952 (published edition)"
accessed: 2026-10-13
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://doi.org/10.15223/policy-029"
csl-type: proceedings-article
bib-checked: 2026-10-13
---

# Autonomous Microgrid Restoration Using Grid-Forming Inverters and Smart Circuit Breakers

**Provenance.** [NREL preprint](https://docs.nlr.gov/docs/fy22osti/78457.pdf) read; three cover pages plus five paper pages. Notice: "Permission from IEEE must be obtained for all other uses" (PDF p.2); no full text reproduced.

**Who is behind it.** Siemens, NREL and IIT Roorkee researchers; DOE SETO award DE-EE0008769. Bibliography/retraction verification pending.

## Facts

- Inverters/breakers use local observations "without communications" (§I, printed p.1). Original proposed architecture, July 2022. ^f1
- Hardware combines 12 inverters, two buses, approximately 30 W/10 W loads and "8 VAC out" (Table II, p.3); islands join at 262 seconds (§IV-B, p.4). Original bench test, 2022. ^f2

## Views

- Authors propose local synchronization, fault isolation and overload retries to reduce restoration coordination needs (§§II,IV); prototype-supported, no quantified field confidence. ^v1

## Summary

Local breakers progressively join energized sections and reject conditions they cannot safely serve. Network availability is removed from that control loop.

## Key numbers

- Bench scale above; medium-voltage behavior tested in modified 9-bus simulation (§§III–IV).

## Methods and limits

Low-voltage hardware plus simulation. No cyberattack injection, compromised local controller or utility-scale test.
