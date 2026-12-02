---
type: "source"
kind: "paper"
title: "Human-Level Actuation for Humanoids"
author: ["Sunbeam, MD-Nazmus"]
issued: 2025-11-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.06796"
doi: "10.48550/arXiv.2511.06796"
arxiv: "2511.06796"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot policy evaluation","Robot hardware endurance and serviceability"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Human-Level Actuation for Humanoids

## Provenance
Imported from `inbox/dot 2026-10-12/Human-Level Actuation - Proposed Metric Not Hardware Validation.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Primary arXiv v1 worked-example§7.1 and aggregation limits§9.3,abstract metadata.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read abstract, introduction, aggregation/measurement requirements, worked-example setup and limitations/conclusion selections. Not all 61 pages or cited biomechanics studies. Single-author preprint; no peer-review or independent adoption established. Author affiliation: Teragon Research; incentives include promoting the proposed metric.

CC BY 4.0; attributed summary and commentary.

- Bibliographic/edition checks: Author MD-Nazmus Sunbeam and date2025-11-10 match arXiv;single-author61-page work.

## Facts
- The example's inputs are synthetic (§7.1), despite §7.2's measurement-style narration. It illustrates computation, not a tested robot's performance. Exact excerpt checked: "synthetic" (§7.1,HTML line2388). [Read source](https://arxiv.org/html/2511.06796v1). Source edition dated 2025-11-10; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- The score uses linear sums (§9.3) across tasks, joints and six features. Weights therefore permit compensation between strengths and weaknesses. Exact excerpt checked: "linear sums" (§9.3,HTML line2929). [Read source](https://arxiv.org/html/2511.06796v1). Source edition dated 2025-11-10; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

- The synthetic worked example uses 12 actuated joints and three tasks (Walk, Stairs, Reach), obtaining a "final score of HLAS = 0.636" (§7.10, physical PDF p.45; synthetic status §7.1, pp.38–39). Original illustrative computation, edition 2025-11-10; checked 2026-10-14. This is not an observed robot score or task-success percentage. ^f5

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Sunbeam proposes joint-angle/rate-specific simultaneous torque/power coverage, with workspace, bandwidth, efficiency and thermal factors. Useful measurement vocabulary, but low evidential weight for actual humanoid readiness. A score of 0.8 is a weighted index, not evidence of 80% human task success. Library inference: retain disaggregated operating maps and prerequisite failures rather than inferring substitutability from an aggregate score. The paper itself recognizes compensability and reference-population limitations. ^v1

## Additional limits checked — 2026-10-14
The following observations originated in the dot draft and were checked against the primary PDF during this conversion pass. Existing block IDs are preserved.

- Sunbeam states: "It does not directly capture whole-body coordination, redundancy resolution, or controller quality." (§9.2, physical PDF p.51). Original author limitation, edition 2025-11-10; checked 2026-10-14. Integrated task benchmarks remain separate from HLAS. ^f3
- HLAS tests "do not address hour-scale or day-scale endurance" (§9.5, physical PDF p.53). Original author limitation, edition 2025-11-10; checked 2026-10-14. Short-duration scoring is not industrial reliability evidence. ^f4

## Summary

Sunbeam proposes a biomechanics-based framework for making humanoid actuation claims measurable. A standardized joint-coordinate atlas relates robot axes and functional ranges of motion to human anatomy. Human-Equivalence Envelopes then ask whether a joint simultaneously supplies human-referenced torque and mechanical power at the same joint angle and rate, weighted by the positive work associated with a task. The Human-Level Actuation Score aggregates workspace, envelope coverage, bandwidth, efficiency and thermal factors through task, joint and feature weights.

The proposed measurement procedures use continuous-safe operating maps rather than separate peak torque and no-load speed specifications. They call for representative inertia, thermal settling, torque-mode frequency sweeps, bus-power accounting, and published raw logs. Integrated task tests are recommended to check whether joint measurements translate to whole-robot capability, but those tests do not enter the scalar score directly.

The worked example is explicitly hypothetical and uses synthetic values. Its nominal score illustrates arithmetic and sensitivity to task and feature weights, rather than an observed robot result. The paper acknowledges that linear aggregation permits compensation between deficits and strengths, and that the selected human reference population and laboratory task bands limit generalization. HLAS does not directly capture whole-body coordination, disturbance recovery or hour- and day-scale endurance.

## Key numbers

- Synthetic worked example: 12 actuated joints, three tasks (Walk, Stairs, Reach), and HLAS = 0.636 (§§7.1–7.2, 7.10; physical PDF pp.38–39,45; ^f1 and ^f5). These are hypothetical inputs and arithmetic, not measured task success.

## Methods and limits

A biomechanics reference and joint-angle/rate demand bands are combined through linear aggregation of six features. The worked example supplies synthetic inputs. Whole-body coordination and controller quality remain outside the scalar score (§9.2, physical PDF p.51); linear sums permit compensation between deficits and strengths (§9.3, p.51). Laboratory task bands and test conditions limit transfer, while minute-scale tests do not establish hour- or day-scale endurance (§9.5, p.53). No independent measured robot validation was established by this reading.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2511.06796) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text reading update — 2026-10-14

The conversion pass checked §§7.1–7.2,7.10,9.2–9.3 and9.5 against the complete arXiv v1 PDF. Retained f3 and f4 now include exact quotes; f5 records the synthetic example result. Summary, Key numbers and Methods and limits were added from that reading. Original import and affiliation-reading boundaries remain above.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2511.06796\"". Frontmatter now uses that verified record and its retraction check. Previous issued: "2025-11-10". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
