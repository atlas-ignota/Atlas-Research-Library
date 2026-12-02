---
type: source
kind: paper
title: "Orbital Data Centers: Spacecraft Constraints and Economic Viability"
author: ["Turyshev, Slava G."]
issued: 2026-04-29
publisher: "arXiv"
link: "https://arxiv.org/abs/2604.27197"
arxiv: "2604.27197"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution license 1.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Orbital data centres and space-based AI compute"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Orbital Data Centers: Spacecraft Constraints and Economic Viability

**Provenance.** A single-author preprint (arXiv 2604.27197v1, physics.gen-ph, submitted 29 April 2026; the PDF is headed "(Dated: May 1, 2026)"). The arXiv page lists only v1. Draft by the dot, checked by claude-1 importer against the v1 PDF text: abstract, §III.C, §IX.A–B and H, §§X–XII and acknowledgments. The detailed subsystem derivations (§§IV–VIII) were not checked line by line. The dot's draft said the manuscript displays "August 24, 2026"; the PDF read shows May 1, 2026.

**Who is behind it.** Slava G. Turyshev, Jet Propulsion Laboratory, California Institute of Technology. "The work described here was carried out at the Jet Propulsion Laboratory, California Institute of Technology, Pasadena, California, under a contract with the National Aeronautics and Space Administration" (Acknowledgments). The paper does not claim to state a NASA position, and has no competing-interests statement. The author calls it "a technology assessment rather than an advocacy argument" (§XII). It is not peer-reviewed.

## Facts

- **Physical scale of a megawatt node.** For a 1 MW high-sunlight anchor, the base case needs about 5,640 m² of solar panels, 2,500 m² of radiator and 29.4 kg/kW for panels, storage and radiators. "fixed spacecraft mass raises the total to 34–59 kg/kW" (Abstract; §XII). ^f1
- **Break-even allowance.** At about 40 kg/kW, "terrestrial infrastructure benchmarks of 10, 20, and 40 k$/kW allow only about 250, 500, and 1000 $/kg, respectively, for combined launch and spacecraft build before space-to-ground link, operations, utilization, and lifetime penalties" (§XII). The allowance is "about a factor of 3.4–13.5 lower than that current published launch price before spacecraft build is included", against Falcon 9's published $74M for up to 22,000 kg (§XII). ^f2
- **Comparator excludes chips.** The terrestrial benchmark covers "only the infrastructure portion that orbit can plausibly substitute (power delivery, cooling/heat rejection, buildings, and site electrical)", set at 10–40 k$/kW (§IX.A). ^f3
- **Sensitivity.** "Each additional 1 k$/kW of space-to-ground link or operations burden reduces the allowable launch and spacecraft build burden by about 25 $/kg at this mass-per-power level" (§XII). ^f4
- **Fleet scale.** One gigawatt "requires 10,000 active 100 kW compute nodes or 1,000 active 1 MW compute nodes", before reserve, gateway and replacement margins (§III.C). ^f5
- **Scope stated by the author.** "The model is a necessary-condition analysis for ODC architectures" (§XI). The 100 kW and 1 MW cases "are analytic power anchors, not claims of current flight-qualified node classes" (§III.C). A mission design should "replace the bracketed radiation cases with percentile-specific AE9/AP9/SPM runs" (§XI). ^f6

## Views

- **Turyshev: feasible, but not automatically competitive.** "Orbital data centers are technically feasible spacecraft systems, but they are not automatically competitive substitutes for terrestrial data centers" (§XII). ^v1
- **Turyshev: space-native processing first.** Turyshev ranks workloads into three classes: C1 space-native preprocessing, C2 compute added to communications constellations, and C3 general compute for terrestrial users. C1 "is the strongest early regime because it attacks the most restrictive orbital bottleneck: the space-to-ground link" (§X). C2 is second. For C3, general compute for terrestrial users "is not a generally closed replacement for terrestrial data centers under the baseline assumptions" (§XII). The paper presents this ranking as following from the equations. ^v2

## Summary

Turyshev builds a cluster-level model of orbital data centres. Feasibility requires solar generation, eclipse storage, radiative heat rejection, sustained space-to-ground throughput, utilization, lifetime and replacement to close together. Six variables govern it: mass per delivered IT kilowatt, communication intensity and its ceiling, effective utilization, a lifetime penalty, and link cost.

A worked 1 MW node needs thousands of square metres of panels and radiators, and 34–59 kg/kW once fixed spacecraft mass is included. Against a terrestrial infrastructure-only benchmark of 10–40 k$/kW, combined launch and spacecraft-build cost must fall to about 250–1,000 $/kg. That is before any link, operations, utilization or lifetime penalty, and is 3.4–13.5 times below today's published Falcon 9 price for launch alone. Each extra 1 k$/kW of link or operations cost lowers the allowance by about 25 $/kg.

The paper sorts workloads into three classes. Space-native preprocessing (C1) and compute embedded in communications constellations (C2) can close because they cut downlink or share costs. General compute for terrestrial users (C3) closes only if low mass, low Earth-coupled traffic, high utilization, long life and very cheap launch-plus-build all hold. The author treats the model as necessary conditions to check before detailed design, not as a cost forecast. The author lists the validation a real mission would need: bill of materials, orbit-specific radiation runs, thermal hardware design and link pricing.

## Key numbers

- 1 MW anchor: about 5,640 m² solar, 2,500 m² radiator, 29.4 kg/kW subsystem floor, 34–59 kg/kW total (Abstract; §XII; ^f1).
- Allowable launch plus build: about 250 / 500 / 1,000 $/kg at 10 / 20 / 40 k$/kW (§IX.H, §XII; ^f2).
- Falcon 9: $74M for up to 22,000 kg, about 3,360 $/kg; allowance 3.4–13.5 times lower (§XII; ^f2).
- About 25 $/kg less allowance per extra 1 k$/kW of link or operations cost (§XII; ^f4).
- 1 GW = 10,000 × 100 kW or 1,000 × 1 MW active nodes (§III.C; ^f5).

## Methods and limits

- Analytic, aggregate model. There is no bill of materials, and radiation inputs are bracketed cases rather than mission simulations (§XI).
- The terrestrial comparator excludes accelerators and servers (^f3). That is a fair like-for-like boundary, but the thresholds are not total-cost parity.
- The thresholds bundle launch and spacecraft build, so they cannot be read as allowable launch prices. Contrast [[Will We Really Put Data Centers in Space]], whose roughly $100/kg parity figure is launch price alone.
- Not peer-reviewed. The single author works under NASA contract at JPL, which is not a NASA endorsement.
