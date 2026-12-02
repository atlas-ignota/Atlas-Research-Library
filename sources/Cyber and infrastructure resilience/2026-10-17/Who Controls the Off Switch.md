---
type: "source"
kind: "paper"
title: "Who Controls the off Switch?"
author: ["Anderson, Ross","Fuloria, Shailendra"]
issued: "2010-10"
publisher: "2010 First IEEE International Conference on Smart Grid Communications"
link: "https://doi.org/10.1109/SMARTGRID.2010.5622026"
doi: "10.1109/smartgrid.2010.5622026"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Smart-meter remote switching, attack exposure and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Who Controls the off Switch?

**Provenance.** Read the six-page author manuscript [hosted by Cambridge](https://www.cl.cam.ac.uk/archive/rja14/Papers/meters-offswitch.pdf), including its attack scenarios, architecture proposals and acknowledgement; found from the lane question and followed its citations. DOI helper verifies this work. This is a 2010 design argument, not a meter census, grid simulation or incident report.

**Who is behind it.** Both authors were at Cambridge's Computer Laboratory, bringing security engineering and security economics expertise. Fuloria's research was funded by ABB; the acknowledgement says the article need not express ABB's views. The paper advocates treating mass service denial as a strategic design issue. Its forceful disaster language expresses the authors' assessment.

## Facts

- The paper's motivating failure model is meters “controlled from a single head-end” (§III, manuscript p.3). As of 2010; original hypothetical architecture, **not** a measured number of meters reachable through an actual US head-end. ^f1
- The proposed architecture distinguishes a sealed metrology unit from an upgradeable executive unit that handles communications and cryptography (§IV.D, manuscript p.5): “an executive unit which is upgradeable”. As of 2010; original architectural discussion rather than a survey of deployed products. ^f2

## Views

- Anderson and Fuloria argue that protecting generation and transmission alone is insufficient if attackers can disable household supplies through metering control (§I–III). Their scenario combines unauthorized disconnects with loss of recoverable control credentials; asserted days/weeks of interruption and years of equipment replacement are scenario consequences, not observed restoration measurements. No confidence interval or throughput model is supplied. ^v1
- They recommend shared control, recovery keys, command rate limits, local override and published safety cases (§IV–V). Their central concern is that a recovery mechanism can itself become an attack mechanism; cryptography must address compromised principals and recovery governance, alongside ordinary command authentication. These are proposals, not evidence of implemented safeguards. ^v2

## Summary

This early paper identifies a distinct service-denial pathway created by combining remote supply switches, remote software changes and cryptographic control of large meter populations. Its focus is the ability to deprive customers of electricity even if central grid assets remain intact. It also considers accidental software failures, rather than attributing the risk solely to hostile actors.

The main analytical contribution is architectural. Separating supplier authority, vendor update authority and backup authority does not automatically solve recovery: any key able to rescue another supplier's customers may also broaden the scope of a compromise. Shared authorization, bounded takeover rates and offline recovery material are proposed responses. The authors also distinguish mandatory physical interruption from price-based demand response, preferring the latter where feasible.

## Key numbers

- No empirical US disconnect-switch count, actual per-head-end population, switching throughput, frequency excursion or mass-event measurement is provided. The large populations in the paper are scenarios or contemporary deployment claims and are not adopted here as current counts.

## Methods and limits

- Qualitative threat modelling and protocol/governance reasoning. No electrical network simulation, installed-system penetration test or validated restoration-capacity estimate.
- UK policy descriptions and proposed deployment dates are historical; do not transfer them to the present GB design. Compare [[The smart security behind the GB Smart Metering System]].
