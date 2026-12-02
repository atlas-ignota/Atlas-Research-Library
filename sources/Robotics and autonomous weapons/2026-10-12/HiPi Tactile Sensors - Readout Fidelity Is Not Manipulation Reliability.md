---
type: "source"
kind: "paper"
title: "HiPi: Reproducible High-Fidelity Piezoresistive Sensors for Robotic Manipulation"
author: ["Lin, Changyi", "Haque, Raihan", "Wang, Hui-Ping", "Zhao, Ding"]
issued: 2026-06-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.11372"
doi: "10.48550/arXiv.2606.11372"
arxiv: "2606.11372"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons"]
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

# HiPi: Reproducible High-Fidelity Piezoresistive Sensors for Robotic Manipulation

## Provenance
Imported from `inbox/dot 2026-10-12/HiPi Tactile Sensors - Readout Fidelity Is Not Manipulation Reliability.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Primary arXiv v1 experiment section and author/date header.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Full main text read; code not inspected. June v1 preprint, CMU/General Motors affiliations, developer evaluation. §II-B says three 12-bit readings fit two 16-bit words: 36 versus 32 bits requires an unexplained restriction or information loss; treat packing detail as unresolved. Claimed future open-sourcing in §I is not verification of release availability.

- Bibliographic/edition checks: 2026-06-09 and four authors match; affiliations CMU/General Motors as draft.

## Facts
- The comparison uses the same tactile sensor structure and changes readout electronics (§III). Five categories of printed contact patterns yield average IoU 0.797 versus FlexiTac 0.428; this measures contact-mask reconstruction, not task completion. Exact excerpt checked: "same tactile sensor structure" (§III,HTML lines74–80). [Read source](https://arxiv.org/html/2606.11372v1). Source edition dated 2026-06-09; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- The demonstrated system reports four 16×32 arrays at 220 Hz with a single USB/MCU module (§III). Sampling throughput alone does not establish end-to-end control latency or mechanical bandwidth. Exact excerpt checked: "single USB/MCU module" (§III,HTML line84). [Read source](https://arxiv.org/html/2606.11372v1). Source edition dated 2026-06-09; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

The authors argue electronics and fabrication redesign bridge fidelity and reproducibility. A useful controlled hardware comparison; limited evidence for durability, calibrated force accuracy, safe contact or autonomous manipulation improvement. No new transduction principle is claimed. ^v1

## Summary
Changing tactile readout electronics improves reconstruction in a controlled comparison. Sampling speed and mask fidelity do not directly measure manipulation reliability or safe contact.

The comparison uses the same tactile sensor structure and changes readout electronics (§III). Five categories of printed contact patterns yield average IoU 0.797 versus FlexiTac 0.428; this measures contact-mask reconstruction, not task completion. The demonstrated system reports four 16×32 arrays at 220 Hz with a single USB/MCU module (§III). Sampling throughput alone does not establish end-to-end control latency or mechanical bandwidth.

The authors argue electronics and fabrication redesign bridge fidelity and reproducibility. A useful controlled hardware comparison; limited evidence for durability, calibrated force accuracy, safe contact or autonomous manipulation improvement. No new transduction principle is claimed.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- The comparison uses the same tactile sensor structure and changes readout electronics (§III). Five categories of printed contact patterns yield average IoU 0.797 versus FlexiTac 0.428; this measures contact-mask reconstruction, not task completion. (Checked fact f1.)
- The demonstrated system reports four 16×32 arrays at 220 Hz with a single USB/MCU module (§III). Sampling throughput alone does not establish end-to-end control latency or mechanical bandwidth. (Checked fact f2.)

## Methods and limits
- Importer reading: Primary arXiv v1 experiment section and author/date header.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Commercial PCB assembly removes manual soldering (§II-B); FPCB layers reduce manual alignment. No complete dollar BOM, production-yield distribution or cross-laboratory build study is reported. ^f3

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2606.11372) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2606.11372](https://arxiv.org/pdf/2606.11372). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2606.11372\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Lin, Changyi","Haque, Raihan","Wang, Hui-Ping","Zhao, Ding"]. Previous issued: "2026-06-09". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
