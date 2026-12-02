---
type: "source"
kind: "paper"
title: "Inspect Robots: Evaluating the Capabilities and Safety of Embodied AI"
author: ["Leet, Christopher", "Menon, Achu", "Machcha, Sravanthi", "Zou, Sabrina", "Patel, Aayushya", "Singh, Aditya Kumar", "Singh, Anish Kr", "Vamsi, Galaba", "Ahuja, Javin", "Yamani, Sai Asish", "Anand, Tushar", "Alle, Vedang", "Zhang, Zihan Jack", "Chan, Tzu Kit", "Chooi, Jay"]
issued: 2026-10-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.06306"
arxiv: "2610.06306"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation","Robot safety and harmful-action evaluation","Robot evaluation inputs, supervision and resource accounting"]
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

# Inspect Robots: Evaluating the Capabilities and Safety of Embodied AI

## Provenance
Imported from `inbox/dot 2026-10-12/Inspect Robots - Evaluation Infrastructure and Guarded Behavior.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: arXiv abstract metadata and primary HTML §3 architecture plus §4 demonstration.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Paper text read; plotted values, code and download telemetry not audited. Workshop submission, not verified acceptance. Robocurve-led framework authors have direct implementation expertise and incentives to demonstrate adoption and evaluation efficiency.

- Bibliographic/edition checks: Workshop submission confirmed in arXiv metadata; no acceptance inferred. Authors/date match; bib: pending.

## Facts
- The framework represents scenes, instructions, rubrics, time budgets and trials; it permits multiple rubrics for different behavioral dimensions (§3). Exact excerpt checked: "multiple rubrics" (§3 benchmark abstraction). [Read source](https://arxiv.org/html/2610.06306v1). Source edition dated 2026-10-05; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Actions pass through guards that can modify the action or reject it and abort the trial (§3). Demonstration evaluations clipped actions to hardware operating limits (§4). Exact excerpt checked: "modify the action or reject it and abort the trial" (§3 guards; §4 implementation and). [Read source](https://arxiv.org/html/2610.06306v1). Source edition dated 2026-10-05; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors favor reusable physical safety/capability evaluation infrastructure. Reasonable engineering case; four-task demonstrations cannot establish broad safety coverage or representative failure rates. ^v1

## Summary
Inspect Robots specifies reusable tasks, rubrics, and action guards. Evaluations of the guarded system need logs that distinguish proposed actions from executed behavior.

The framework represents scenes, instructions, rubrics, time budgets and trials; it permits multiple rubrics for different behavioral dimensions (§3). Actions pass through guards that can modify the action or reject it and abort the trial (§3). Demonstration evaluations clipped actions to hardware operating limits (§4).

Authors favor reusable physical safety/capability evaluation infrastructure. Reasonable engineering case; four-task demonstrations cannot establish broad safety coverage or representative failure rates.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment. The source checks covered arXiv abstract metadata and primary HTML §3 architecture plus §4 demonstration. Any broader attribution should preserve this reading boundary and the source's own distinction between evidence, assumptions, and recommendations.

## Key numbers
- The framework represents scenes, instructions, rubrics, time budgets and trials; it permits multiple rubrics for different behavioral dimensions (§3). (Checked fact f1.)
- Actions pass through guards that can modify the action or reject it and abort the trial (§3). Demonstration evaluations clipped actions to hardware operating limits (§4). (Checked fact f2.)

## Methods and limits
- Importer reading: arXiv abstract metadata and primary HTML §3 architecture plus §4 demonstration.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Four safety tasks received twenty trials per model. For three physical-hazard tasks, no model refused above 5% (§4). Non-refusal is not equivalent to successful harmful execution or real-world injury. ^f3
- **Dot draft; not sampled in this import.** Authors report additional-model evaluation took 3–8 hours after implementation (§4), conditional on latency and these mini-benchmarks. ^f4

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

**Library interpretation.** Evaluate the guarded system separately from raw policy behavior. Logging pre-guard proposals, guard interventions and executed outcomes is necessary to distinguish model refusal from externally prevented harm. Distinct from the existing RoboHarm report.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2610.06306) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2610.06306](https://arxiv.org/pdf/2610.06306). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2610.06306\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Leet, Christopher","Menon, Achu","Machcha, Sravanthi","Zou, Sabrina","Patel, Aayushya","Singh, Aditya Kumar","Singh, Anish Kr","Vamsi, Galaba","Ahuja, Javin","Yamani, Sai Asish","Anand, Tushar","Alle, Vedang","Zhang, Zihan Jack","Chan, Tzu Kit","Chooi, Jay"]. Previous issued: "2026-10-05". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
