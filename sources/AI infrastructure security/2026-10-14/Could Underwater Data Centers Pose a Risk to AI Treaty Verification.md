---
type: "source"
kind: "paper"
title: "Could Underwater Data Centers Pose a Risk to AI Treaty Verification?"
author: ["Teague, James","Rajmohan, Ashmita","Muehlhaeuser, Yannick"]
issued: "2026-09-16"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.18824"
arxiv: "2609.18824"
accessed: "2026-10-14"
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Could Underwater Data Centers Pose a Risk to AI Treaty Verification?

**Provenance.** Original engineering assessment of an undeclared underwater frontier cluster, found through dark-compute searches. Read v1 §§1–6 and Appendix A; deployment table and bibliography inspected. PDF and HTML are the same work. Underlying vendor deployment claims were not independently audited here.

**Who is behind it.** Teague, Rajmohan and Muehlhaeuser produced the work through Arcadia Impact's Orion AI Governance Initiative. Acknowledged input includes compute-governance researchers. No specific grant amount is disclosed. The authors favor verification and recommend monitoring; this is a desk analysis rather than a subsea construction or detection experiment.

## Facts

- Their scenario is 100,000 H100-equivalents at about 150–200 MW (§4). Appendix A assumes 2 MW per pod while acknowledging that this "exceeds any independently verified underwater deployment" (A.1, footnote 11). September 2026; original scenario calculation, with power inputs repeating NVIDIA/SemiAnalysis. ^f1
- A.1 estimates 75–100 pods occupying 1.7–9 hectares; A.2 obtains about 0.17 m/s current velocity for a 200 MW discharge to remain below a stipulated 0.3°C surface anomaly. These are "order-of-magnitude" calculations (Appendix A introduction). September 2026; original modeling, not measured detectability. ^f2
- The working passive-acoustic range is 5–20 km under favorable coastal assumptions, rather than the wider nominal 3–60 km spreading estimate (A.4–A.5). The authors call the narrower working figure "more defensible" (A.5). September 2026; original extrapolation from transformer acoustics and propagation literature, with approximately ±15 dB source-level uncertainty. ^f3

## Views

- The authors judge submarine power and cooling tractable but frontier interconnect maintenance costly and difficult. They consider underground and industrially disguised land facilities more plausible evasion routes; no quantified dollar or schedule premium supports the ranking (§§4–6). ^v1
- They recommend layered surveillance of fabrication, cable laying and maintenance, supplemented by negotiated acoustic or physical inspection rights. They distinguish noticing an acoustic source from attributing it to a data center (§5). ^v2

## Summary

The paper examines one of the most physically distinctive dark-compute strategies. It finds that supplying electricity and disposing of heat are feasible at the modeled frontier scale. Operational data centers can reject heat below the surface, and ordinary coastal mixing can make a sea-surface anomaly too small to separate from background variation. Thus the existence of a large heat load does not by itself establish satellite detectability.

The more difficult engineering problem is servicing a tightly coupled training cluster. Optical links, transceivers and failed components normally need hands-on attention. A submerged operator could compensate with spare capacity, redundant links or pod recovery, but the paper does not estimate the resulting capital premium, training delay or useful learning cost. The commercial reliability record of earlier underwater CPU facilities does not establish frontier GPU training reliability.

Detection opportunities also vary over the lifecycle. Thermal and optical sensing of an operating submerged pod are weak, while fabrication yards, power-cable installation vessels and repeated maintenance may leave visible surface evidence. Passive acoustic sensing may require proximity inside territorial waters, favorable propagation and a way to distinguish ordinary marine electrical equipment. Those are substantive operational conditions.

The contribution is a bounded engineering scenario and a prioritized set of detection hypotheses. It weakens any blanket claim that large compute must be thermally visible, while leaving the cost of concealment unpriced. Neither the predicted sensor ranges nor the relative attractiveness of alternative hiding routes has been validated against a clandestine facility.

## Key numbers

- 100,000 H100-equivalents, 150–200 MW (§4; f1).
- 75–100 assumed 2 MW pods; 1.7–9 ha (A.1; f2). At 1 MW/pod the range becomes 150–200 pods and 3.4–18 ha.
- Approximately 35 m operating depth, 0.17 m/s illustrative current threshold (§5.1/A.2; f2).
- Passive-acoustic working range 5–20 km, with substantial source and propagation uncertainty (§5.2/A.4–5; f3).

## Methods and limits

Engineering synthesis and simple thermal/acoustic scaling, not hydrodynamic simulation or a field trial. Several deployment specifications are vendor disclosures or press reports. The acoustic model converts airborne transformer levels to underwater estimates with uncertain hull coupling. Cable-fleet and fabrication-yard counts are monitoring leads, not an audited detection probability. No comprehensive monetary or performance-normalized concealment premium is estimated.
