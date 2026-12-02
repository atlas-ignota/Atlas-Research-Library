---
type: "source"
kind: "paper"
title: "Agent as Policy for Robotic Manipulation"
author: ["Jia, Mengzhao", "Lin, Yang", "Zhang, Xixin", "Zhang, Zhihan", "Liu, Xiaobai", "Jiang, Meng"]
issued: 2026-09-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.12541"
arxiv: "2609.12541"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot policy evaluation","Robot evaluation inputs, supervision and resource accounting"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
---

# Agent as Policy for Robotic Manipulation

## Provenance
Imported from `inbox/dot 2026-10-12/Agent as Policy for Robotic Manipulation - Capability and Resource Boundaries.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Version metadata, main system description, Table 1 caption and full eight rows.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read full main text, implementation/protocol appendices A–C and D timing analysis; code/videos unaudited. Authors’ preprint; limited independent validation and small samples.

- Bibliographic/edition checks: Use version-pinned link https://arxiv.org/abs/2609.12541v3; first version 2026-09-11, version read 2026-09-28. Keep bib: pending.

## Facts
- The system achieved at least 80% success in seven of eight configurations, with five or ten trials each (Table 1: successful trials over total trials). These are selected tabletop tasks, not a representative robotics distribution. Exact excerpt checked: "successful trials over total trials" (Table 1 caption and eight rows, HTML lines 180–253). [Read source](https://arxiv.org/html/2609.12541v3). Source edition dated 2026-09-28; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Main time/cost averages use only on successful trials except throwing (Table 1). Costs are API-price estimates and omit hardware/operator costs. Exact excerpt checked: "only on successful trials" (Table 1 caption, HTML line 180). [Read source](https://arxiv.org/html/2609.12541v3). Source edition dated 2026-09-28; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors argue runtime programming and feedback enable flexible physical execution. Moderate weight for feasibility, weak evidence of general reliability. Saved-experience transfer results use only five trials per condition. ^v1

## Summary
Runtime programming can execute diverse tabletop tasks, while small trial counts and success-conditioned cost reporting leave production reliability and total cost uncertain.

The system achieved at least 80% success in seven of eight configurations, with five or ten trials each (Table 1: successful trials over total trials). These are selected tabletop tasks, not a representative robotics distribution. Main time/cost averages use only on successful trials except throwing (Table 1). Costs are API-price estimates and omit hardware/operator costs.

Authors argue runtime programming and feedback enable flexible physical execution. Moderate weight for feasibility, weak evidence of general reliability. Saved-experience transfer results use only five trials per condition.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- The system achieved at least 80% success in seven of eight configurations, with five or ten trials each (Table 1: successful trials over total trials). These are selected tabletop tasks, not a representative robotics distribution. (Checked fact f1.)
- Main time/cost averages use only on successful trials except throwing (Table 1). Costs are API-price estimates and omit hardware/operator costs. (Checked fact f2.)

## Methods and limits
- Importer reading: Version metadata, main system description, Table 1 caption and full eight rows.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Baseline comparison charges full shared preparation overhead per successful run, without amortization (§4.2.3). This supports one-off-task comparison, not recurring production economics. ^f3
- **Dot draft; not sampled in this import.** The agent receives calibrated depth and robot-state feedback (§3.2: depth values aligned with the image pixels); comparisons with RGB-only studies are not matched-input comparisons. ^f4

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

**Library interpretation.** High task success can coexist with tens-of-minutes execution. Separate agent, sensors, control software, retries and supervision before extrapolating automation speed or safety.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2609.12541v3](https://arxiv.org/pdf/2609.12541v3). The library does not contain a new complete reproduction from this pass.

