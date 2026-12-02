---
type: "source"
kind: "paper"
title: "Low cost, easily manufactured, highly flexible strain and touch sensitive fiber for robotics applications"
author: ["Herrera, Christian Diaz","Raste, Srushti","Liu, Simin","Modeste, Miles","Jiyang","Yin","McCall, Katelyn","Yao, Yuxing Jared","Chahal, Roopkamal","Chidley, Simon","Ha, Trung","Westmoreland, T. David","Roberts, Sonia"]
issued: 2026-06-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.13352"
doi: "10.48550/arXiv.2606.13352"
arxiv: "2606.13352"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hardware costs and manufacturing tradeoffs","Robot hand and tactile-sensor evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
csl-type: preprint
---

# Low cost, easily manufactured, highly flexible strain and touch sensitive fiber for robotics applications

## Provenance
Imported from `inbox/dot 2026-10-12/Low-Cost Sensor Fiber - Repairability and Scaling Trade-Offs.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: arXiv v1 abstract metadata and primary HTML manufacturing §II-B, characterization context, endurance §V-B.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Full main text read; supplementary video and code not audited. Wesleyan preprint with NSF support, evaluated by developers. Thread batches differed despite one supplier. One-sensor thermal regression and three baked sensors cannot establish broad environmental robustness. No cost-normalized manufacturing yield or deployment failure-rate study.

- Bibliographic/edition checks: Authors/date/title match; bib: pending.

## Facts
- A 20-cm fiber takes under 2 minutes to make (§II-B), using commercial thread and silicone tubing. This excludes robot electronics and calibration. Exact excerpt checked: "under 2 minutes" (§II-B). [Read source](https://arxiv.org/html/2606.13352v1). Source edition dated 2026-06-11; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Endurance evidence is one sensor fiber 1000 times (§V-B), with drifting resistance. That is not a population lifetime estimate. Exact excerpt checked: "one sensor fiber 1000 times" (§V-B). [Read source](https://arxiv.org/html/2606.13352v1). Source edition dated 2026-06-11; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors prioritize accessible DIY, educational and under-resourced robotics over optimized factory production. Their explicit manufacturing and repair trade-offs are useful counterexamples to equating inexpensive inputs with scalable, stable sensing. Five-fiber stretch characterization and demonstrations establish feasibility, not general precision or certified collision avoidance. ^v1

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Repair produces a reduction in sensitivity (§V-A) and greater noise; restoring continuity is not restoring original calibration. ^f3
- **Dot draft; not sampled in this import.** Faster loose stuffing is not scalable to industrial production (§VIII-A). Fluid-filled alternatives are preliminary; all tested silicone versions lost conductivity within seven days (§VIII-B: within 7 days). ^f4

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2606.13352) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2606.13352](https://arxiv.org/pdf/2606.13352). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2606.13352\"". Frontmatter now uses that verified record and its retraction check. Author names retain the document byline because the registry name formatting is incomplete or malformed. Previous issued: "2026-06-11". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): extended reading

**Provenance.** Manufacturing, resistive/capacitive characterizations, degradation/repair, robotics demonstrations, scalability discussion and conclusions; supplementary video/code not audited. No explicit document-wide confidentiality/reproduction prohibition located; material-supplier statements and cost claims are part of the research text.

### Additional checked passages

- "under 2 minutes" (§II-B, physical p2). Original source; checked 15 October 2026. ^c2ft-20261015-summary-3-f1
- "one sensor fiber 1000 times" (§V-B, physical p4). Original source; checked 15 October 2026. ^c2ft-20261015-summary-3-f2

## Summary

The authors build a flexible conductive fiber from electroplated thread enclosed in silicone tubing, using inexpensive off-the-shelf materials and a needle-like tool. The fiber can act as a resistive strain sensor or be knitted into capacitive touch and near-field sensors. Demonstrations include triggering an assistive grasp, controlling a pneumatic strap, estimating a flexible object's pose, and making a robot arm respond to touch or follow a hand. These demonstrate feasibility for accessible robotics rather than certified safety performance.

The work prioritizes hobbyist, educational and under-resourced settings. Short fibers can be made quickly, but batch variation, hysteresis, resistance drift and thermal sensitivity require calibration and careful interpretation. Repair restores electrical continuity while reducing sensitivity and increasing noise. The endurance test stretches one fiber 1,000 times and observes drift, so it cannot estimate a population lifetime or failure-rate distribution.

Two scaling alternatives illustrate trade-offs. Looser stuffing speeds manufacture for capacitive applications but still needs manual attention and is unsuitable for the larger deformations used in strain sensing. Conductive fluid filling is more amenable to continuous production but requires additional equipment and more involved repairs. In a small proof of concept, all silicone-tubed fluid samples lost conductivity within seven days; some latex/ethylene-glycol combinations remained conductive for fourteen days with changing resistance. Inexpensive material inputs therefore do not establish scalable yield, consistent calibration or durable field sensing.

## Key numbers

- Materials listed at $0.07/ft for conductive thread and $0.94/ft for silicone tubing; a loop-style needle threader costs $2. A 20cm fiber takes under two minutes to make, excluding electronics/calibration. (Abstract p 1; §II-B p 2).
- Five fibers underwent five cycles to 30% strain; the reported gauge factor was 0.28 at 30% strain, with 19.5% hysteresis. (§III-B and Figure 3, physical p 3).
- One fiber was stretched 1,000 times; three fibers were baked at 55°C for one hour. Drift and degraded sensitivity were observed. (§V-B/C and Figure 6, physical p 4).
- All tested silicone fluid-filled fibers lost conductivity within seven days; proof-of-concept readings covered fourteen days. (§VIII-B, physical pp 7-8).

## Methods and limits

- Developer-run bench tests use a testing machine and multimeter, small specimen groups, and demonstrations on selected robots; no independent replication or field reliability study.
- One-sensor temperature regression, one-fiber endurance and three heated specimens cannot establish environmental robustness or population lifetime.
- Thread batches from one supplier differed; initial calibration and rest-reference measurements matter. Repair changes the transfer function rather than restoring original calibration.
- No cost-normalized factory yield, scalable production run or safety-certified collision-avoidance validation is reported; the fluid-filled variant is explicitly preliminary.
