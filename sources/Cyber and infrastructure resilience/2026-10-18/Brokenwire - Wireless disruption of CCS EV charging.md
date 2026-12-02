---
type: "source"
kind: "paper"
title: "Brokenwire: Wireless Disruption of CCS Electric Vehicle Charging"
author: ["Köhler, Sebastian","Baker, Richard","Strohmeier, Martin","Martinovic, Ivan"]
issued: "2023"
publisher: "Proceedings 2023 Network and Distributed System Security Symposium"
doi: "10.14722/ndss.2023.23251"
arxiv: "2202.02104"
link: "https://doi.org/10.14722/ndss.2023.23251"
tier: 1
bib: "verified"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-vehicle charging attacks, grid models and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Brokenwire: Wireless Disruption of CCS Electric Vehicle Charging

**Provenance.** Read the [NDSS published PDF](https://www.ndss-symposium.org/wp-content/uploads/2023/02/ndss2023_s251_paper.pdf), especially abstract and §§VI-VII, pp.9-10; delegate also checked the scalability appendix. DOI and arXiv helpers matched; the 2022 arXiv preprint is another version of this work, not a second source.

**Who is behind it.** Oxford wireless-security researchers and armasuisse Science and Technology. Acknowledged support includes armasuisse, EWZ, Hans-Böckler Foundation and EPSRC. Original controlled and field experiments with operator/government assistance; large-area consequences remain extrapolations.

## Facts

- The evaluation covers "eight vehicles and 20 chargers" overall (abstract). Original experiments, published 2023; these are test-population totals, not simultaneous interrupted sessions. ^f1
- The simultaneous test interrupted "three cars at once" connected to two stations (§VI-B, p.9). Another test had twenty parked vehicles in range, but its occluding vehicles had no chargers: they were not twenty demonstrated interruptions. Original field tests, 2023. ^f2
- A field charging session was disrupted "from 47 m away with just under 700 mW" of radio output (§VI-B, p.9). This is transmitter power, not switched electrical load; the paper does not measure a grid-wide MW disturbance or give a grid base. Original field result, 2023. ^f3
- Restoring tested sessions required users to "unplug the charging cable" and restart authentication (§VI-B, p.10). Merely ceasing radio interference did not automatically resume tested charging. Original observation, 2023; Plug & Charge recovery was not tested. ^f4

## Views

- Köhler and colleagues judge fleet denial and hub disruption plausible because the wireless effect reaches multiple nearby CCS sessions. Their larger coverage estimates use geometry and signal assumptions; they do not demonstrate internet-based takeover of a national charger fleet (§VII; Appendix A). ^v1

## Summary

Brokenwire interrupts the power-line communications required for CCS charging. A nearby radio signal exploits channel-access behaviour, so the charger and vehicle abort charging for safety. This is a demonstrated physical route to correlated load removal at a charging hub, and to denial of charging, even when the cloud back end is uncompromised.

The evidence scales in distinct steps: a controlled testbed, varied vehicle/charger field tests, three simultaneous sessions, and then a model of larger coverage. The abstract's vehicle and charger totals should not be presented as one synchronized experiment. The twenty parked cars in the occlusion experiment and a larger hub's geometric coverage estimate likewise do not measure twenty or more interrupted charging loads.

The study establishes a local failure mechanism and manual-recovery burden. It provides neither an exploitable internet fleet API nor a measured national-grid consequence. Application to other charging standards and future implementations is partly reasoned transferability rather than tested coverage.

## Key numbers

- Test population eight vehicles/twenty chargers; three simultaneous disrupted sessions at two stations: f1-f2.
- 47 m and under 700 mW are radio range/output, not aggregate electricity demand: f3.

## Methods and limits

Off-the-shelf radio testbed and field experiments with variable propagation, antenna placement and noise. Charger ratings are not actual delivered power. No fleet exploitation, MW-step measurement or grid simulation. Claimed standards-wide transferability exceeds tested implementations.
