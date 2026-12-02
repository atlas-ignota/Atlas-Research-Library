---
type: "source"
kind: "paper"
title: "RCT: A Robot-Collected Touch-Vision-Language Dataset for Tactile Generalization"
author: ["He, Jingbo", "Färber, Michael", "Calandra, Roberto"]
issued: 2026-06-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.31694"
doi: "10.48550/arXiv.2606.31694"
arxiv: "2606.31694"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot hand and tactile-sensor evaluation"]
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

# RCT: A Robot-Collected Touch-Vision-Language Dataset for Tactile Generalization

## Provenance
Imported from `inbox/dot 2026-10-12/RCT Tactile Generalization - Contact Leakage and Sensor-Instance Shift.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: §3/Table 1, §5 sequence-overlap experiment and abstract.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Preprint; main text and Appendix A–D read, code/data not rerun. Presses exclude dynamic exploration and arbitrary geometry. Human labels are subjective; retrieval uses a soft semantic match. Mixed-dataset degradation also changes sampling allocation.

## Facts
- RCT organizes 29,279 frames from 122 materials and three DIGIT sensors by contact sequences (§3), rather than treating adjacent frames as independent interactions. Exact excerpt checked: "contact sequences" (§3). [Read source](https://arxiv.org/html/2606.31694v1). Source edition dated 2026-06-30; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- With the encoder held fixed (encoder is unchanged), tactile-to-text Recall@1 falls 80.01%→62.33% after removing sequence overlap (§5). Holding out materials additionally changes training and test conditions; the further drop is not the same fixed-encoder comparison. Exact excerpt checked: "encoder is unchanged" (§5). [Read source](https://arxiv.org/html/2606.31694v1). Source edition dated 2026-06-30; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors recommend physically meaningful holdouts. No evidence that touch-language learning is inherently useless. Diverse-material results average 25.13±6.14% over three draws, not a confidence interval or general robot success rate. ^v1

## Summary
Tactile retrieval scores can depend heavily on contact-sequence overlap. Physical holdouts distinguish memorizing a contact from transfer across materials and sensor instances.

RCT organizes 29,279 frames from 122 materials and three DIGIT sensors by contact sequences (§3), rather than treating adjacent frames as independent interactions. With the encoder held fixed (encoder is unchanged), tactile-to-text Recall@1 falls 80.01%→62.33% after removing sequence overlap (§5). Holding out materials additionally changes training and test conditions; the further drop is not the same fixed-encoder comparison.

Authors recommend physically meaningful holdouts. No evidence that touch-language learning is inherently useless. Diverse-material results average 25.13±6.14% over three draws, not a confidence interval or general robot success rate.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- RCT organizes 29,279 frames from 122 materials and three DIGIT sensors by contact sequences (§3), rather than treating adjacent frames as independent interactions. (Checked fact f1.)
- With the encoder held fixed (encoder is unchanged), tactile-to-text Recall@1 falls 80.01%→62.33% after removing sequence overlap (§5). Holding out materials additionally changes training and test conditions; the further drop is not the same fixed-encoder comparison. (Checked fact f2.)

## Methods and limits
- Importer reading: §3/Table 1, §5 sequence-overlap experiment and abstract.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** The HCT audit finds all 279 test sequences in training; raw pixels recover the matching sequence in 350/356 frames (§5: without learning). This is sequence recovery, not semantic understanding. ^f3
- **Dot draft; not sampled in this import.** A held-out DIGIT instance scores 21.51% text retrieval despite seen materials (Appendix D: materials visible during training). Sensor transfer and material transfer are distinct tests. ^f4

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2606.31694) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2606.31694](https://arxiv.org/pdf/2606.31694). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2606.31694\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["He, Jingbo","Färber, Michael","Calandra, Roberto"]. Previous issued: "2026-06-30". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
