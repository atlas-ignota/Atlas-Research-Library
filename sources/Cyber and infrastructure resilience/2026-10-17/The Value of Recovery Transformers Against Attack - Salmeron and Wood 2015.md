---
type: "source"
kind: "paper"
title: "The Value of Recovery Transformers in Protecting an Electric Transmission Grid Against Attack"
author: ["Salmeron, Javier","Wood, R. Kevin"]
issued: "2015-09"
publisher: "IEEE Transactions on Power Systems"
link: "https://doi.org/10.1109/TPWRS.2014.2360401"
doi: "10.1109/tpwrs.2014.2360401"
license: "U.S. Government work not protected by U.S. copyright"
tier: 1
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid interdiction models and physical-attack estimates"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Value of Recovery Transformers in Protecting an Electric Transmission Grid Against Attack

**Provenance.** Peer-reviewed extension of interdiction modeling to recovery spares, found while tracing laboratory/DOE restoration models. Read the NPS [archived paper](https://hdl.handle.net/10945/43583), including assumptions and Tables I/IV/V. DOI metadata verified. The wrapper's September 20, 2014 date is acceptance; the article states first publication October 17, 2014 and journal issue September 2015. Tables visually checked.

**Who is behind it.** NPS operations researchers Salmeron and Wood; DTRA support, with Wood also supported by ONR and AFOSR (p.2396). Defensive inventory optimization using benchmark and reliability-council regional data, not a field test of replacement logistics.

## Facts

- **Regional network and loss count.** USRG has over 500 modeled substations and about 5,000 buses, with about 3,000 demand buses (§V.A, p.2400; Table I). In the regional tests "the attacker will interdict exactly ﬁve substations" (§V.D, p.2401). These use the same basic regional dataset as earlier Salmeron work; no physical distance between sites is established. Original model/results, as of 2015. ^f1
- **Explicit replacement assumptions.** Table I assumes 48-hour line repair, 168-hour bus repair and 240-hour replacement for eligible high-voltage transformers with a recovery spare, versus 720 hours without one. Substation loss disables all internal components and recovery is "by component" (p.2400, Table I). Small low-side-voltage transformers are assumed replaceable in 168 hours with unlimited supply. Original assumptions, as of 2015; table visually checked. ^f2
- **Horizon is an input.** "all planning horizons are 720 h" and every damaged component can be repaired or replaced by then (§V.A, p.2400). This is a 30-day modeling assumption, not measured blackout duration. Original assumption, as of 2015. ^f3
- **Energy loss with recovery inventory.** For the five-substation regional scenario, Table IV (p.2401) gives 873.5 GWh unserved with no spares; 620.7, 558.6 and 514.6 GWh with two, three and four optimally selected spares; unlimited spares also yield 514.6 GWh. The outcome column is "Load shed (GWh)"; it is cumulative energy, not MW. Original results, as of 2015; row/column alignment visually checked. ^f4
- **Early cascades excluded.** "ignore short-term cascading outages" (§II, p.2397). The model assigns spares and solves DC OPF over repair states after initial response, rather than simulating blackout propagation or restoration energization. Original scope, as of 2015. ^f5

## Views

- Salmeron and Wood find that a modest inventory can attain the best modeled service benefit even when many more transformer units are damaged. They condition that conclusion on the assumed replacement times and recommend a more detailed study before implementation (§V.D, p.2402). It is a network-specific finding, not a universal spare-to-site ratio. ^v1

## Summary

The paper adds an optimized allocation of scarce, voltage-compatible recovery transformers to a worst-case disruption model. Earlier work held repair durations fixed for every component; here the inventory and its post-event assignment change the time needed to restore a transformer path. DC optimal power flow estimates generation and unserved-energy cost across those repair states.

For the regional five-substation tests, two spares reduce unserved energy from 873.5 to 620.7 GWh, and four reach 514.6 GWh (Table IV). Further inventory does not improve the model objective. The horizon is 720 hours, with replacement in 240 hours when a suitable spare exists versus 720 otherwise. The figures do not say that every affected customer remains without service throughout 30 days.

This is particularly relevant to assessing restoration assumptions in interdiction results: spare compatibility and allocation can materially alter service loss without changing the initiating site count. The result remains conditional on the regional data, chosen target population, idealized replacement times and optimized response. It does not demonstrate actual transport, installation, blackstart or digital-control recovery.

## Key numbers

- Five modeled substations lost: §V.D, p.2401; Facts f1.
- 240/720-hour transformer replacement, 720-hour planning horizon: Table I and §V.A, p.2400; Facts f2–f3.
- 873.5 to 514.6 GWh with zero versus four spares: Table IV, p.2401; Facts f4.

## Methods and limits

Bilevel optimization with mixed-integer spare assignment, DC OPF and Benders decomposition. Regional spare-inventory tests use heuristic reductions of the candidate substation set to make computation practical; unrestricted checks provide support but do not turn every restricted test into an exhaustive full-grid guarantee (§V.D). Generation attack is excluded; spare voltage compatibility is imposed, but replacement times are deterministic. Local physical site boundaries and geography are not independently validated in this reading.
