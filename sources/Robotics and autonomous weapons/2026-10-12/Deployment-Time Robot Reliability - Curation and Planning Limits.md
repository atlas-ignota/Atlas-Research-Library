---
type: "source"
kind: "paper"
title: "Deployment-Time Reliability of Learned Robot Policies"
author: ["Agia, Christopher"]
issued: 2026-03-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.11400"
doi: "10.48550/arXiv.2603.11400"
arxiv: "2603.11400"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Robot evaluation inputs, supervision and resource accounting"]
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

# Deployment-Time Reliability of Learned Robot Policies

## Provenance
Imported from `inbox/dot 2026-10-12/Deployment-Time Robot Reliability - Curation and Planning Limits.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Primary arXiv HTML §3.9 and abstract metadata; thesis publications list.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read CUPID discussion/limitations, STAP introduction, Text2Motion limitations and conclusion/future work. Not the full thesis or experiments; Sentinel already has a separate source note. Author synthesis, favoring his program. ArXiv dates March 12, 2026; title page says August 2026. Importer should reconcile bibliographic dates.

- Bibliographic/edition checks: arXiv submission is 2026-03-12; use this as preprint issued date and label dissertation date separately. kind thesis should normalize to paper or book (schema has no thesis).

## Facts
- CUPID selection procedures ignore interactions between demonstrations (§3.9); influential-data rankings are not complete explanations of policy behavior. Exact excerpt checked: "interactions between demonstrations" (§3.9 selection methods, HTML line 696). [Read source](https://arxiv.org/html/2603.11400v1). Source edition dated 2026-03-12; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Estimating influences over all demonstrations has cost comparable to training (§3.9). Smaller datasets after curation do not imply equivalent total-cost savings. Exact excerpt checked: "comparable" (§3.9 Larger datasets, HTML line 700). [Read source](https://arxiv.org/html/2603.11400v1). Source edition dated 2026-03-12; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Agia argues reliability needs monitoring, data diagnosis and coordination around learned policies. Useful organizing framework, not independent replication of its constituent papers or a complete safety case. Library inference: identify which assumptions each surrounding mechanism relaxes and which it inherits; avoid treating aggregate benchmark improvements as guarantees against rare irreversible failures. ^v1

## Summary
The dissertation organizes monitoring, data diagnosis, and planning around learned policies. Its stated assumptions and computation costs qualify claims that deployment reliability has been solved.

CUPID selection procedures ignore interactions between demonstrations (§3.9); influential-data rankings are not complete explanations of policy behavior. Estimating influences over all demonstrations has cost comparable to training (§3.9). Smaller datasets after curation do not imply equivalent total-cost savings.

Agia argues reliability needs monitoring, data diagnosis and coordination around learned policies. Useful organizing framework, not independent replication of its constituent papers or a complete safety case. Library inference: identify which assumptions each surrounding mechanism relaxes and which it inherits; avoid treating aggregate benchmark improvements as guarantees against rare irreversible failures.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- CUPID selection procedures ignore interactions between demonstrations (§3.9); influential-data rankings are not complete explanations of policy behavior. (Checked fact f1.)
- Estimating influences over all demonstrations has cost comparable to training (§3.9). Smaller datasets after curation do not imply equivalent total-cost savings. (Checked fact f2.)

## Methods and limits
- Importer reading: Primary arXiv HTML §3.9 and abstract metadata; thesis publications list.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Text2Motion assumes a closed-world setting (§5.8), including known relevant objects and externally estimated poses. This restricts inference about open-world deployment. ^f3
- **Dot draft; not sampled in this import.** Curation depends on properties of both the data and the task (§3.7.1): removing demonstrations can harm performance in the reported Square task. ^f4

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2603.11400) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2603.11400](https://arxiv.org/pdf/2603.11400). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2603.11400\"". Frontmatter now uses that verified record and its retraction check. Previous issued: "2026-03-12". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
