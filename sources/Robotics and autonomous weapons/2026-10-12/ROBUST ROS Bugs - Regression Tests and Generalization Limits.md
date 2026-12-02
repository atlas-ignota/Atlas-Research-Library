---
type: "source"
kind: "paper"
title: "ROBUST: 221 bugs in the Robot Operating System"
author: ["Timperley, Christopher S.", "van der Hoorn, Gijs", "Santos, André", "Deshpande, Harshavardhan", "Wąsowski, Andrzej"]
issued: 2024-03-23
publisher: "Empirical Software Engineering"
link: "http://dx.doi.org/10.1007/s10664-024-10440-0"
doi: "10.1007/s10664-024-10440-0"
arxiv: "2404.03629"
accessed: 2026-10-12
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
license: "https://creativecommons.org/licenses/by/4.0"
csl-type: journal-article
oa-url: "https://link.springer.com/content/pdf/10.1007/s10664-024-10440-0.pdf"
oa-version: "publishedVersion"
---

# ROBUST: 221 Bugs in the Robot Operating System

## Provenance
Imported from `inbox/dot 2026-10-12/ROBUST ROS Bugs - Regression Tests and Generalization Limits.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: §3 statistics and limitations; no code or containers executed.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read selection/coding methods, descriptive results/limitations, findings and infrastructure opening; repository README and progress tracker. Selected sections; no containers executed. Academic/industrial collaboration funded by ROSIN, DARPA and AFRL; aims to promote robotics QA research. Authors declare no relevant conflicts.

## Facts
- Corpus contains 221 bugs from seven purposively selected systems; authors explicitly disclaim representativeness of the entire ROS landscape (§3 limitations). These are historical reported bugs, not failure-rate exposure data. Exact excerpt checked: "entire ROS landscape" (§3 limitations). [Read source](https://arxiv.org/html/2404.03629v1). Source edition dated 2024-04-04; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Among 156 fixed startup/runtime bugs, Only 15 had accompanying tests (§3 statistics). Identification used changed-file paths followed by manual checking, not a ROS-wide audit. Exact excerpt checked: "Only 15" (§3 statistics). [Read source](https://arxiv.org/html/2404.03629v1). Source edition dated 2024-04-04; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors favor earlier testing and better behavioral oracles. Moderate descriptive evidence for these selected projects; no causal estimate of intervention effectiveness. The README's linked replication tracker was last changed in 2020 and contains incomplete entries: its age prevents concluding current availability from those statuses. Verify artifacts individually. ^v1

## Summary
ROBUST supplies a historical bug corpus with inspectable failure mechanisms. Purposive sampling and sparse regression tests do not estimate ROS-wide incidence or repair effectiveness.

Corpus contains 221 bugs from seven purposively selected systems; authors explicitly disclaim representativeness of the entire ROS landscape (§3 limitations). These are historical reported bugs, not failure-rate exposure data. Among 156 fixed startup/runtime bugs, Only 15 had accompanying tests (§3 statistics). Identification used changed-file paths followed by manual checking, not a ROS-wide audit.

Authors favor earlier testing and better behavioral oracles. Moderate descriptive evidence for these selected projects; no causal estimate of intervention effectiveness. The README's linked replication tracker was last changed in 2020 and contains incomplete entries: its age prevents concluding current availability from those statuses. Verify artifacts individually.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- Corpus contains 221 bugs from seven purposively selected systems; authors explicitly disclaim representativeness of the entire ROS landscape (§3 limitations). These are historical reported bugs, not failure-rate exposure data. (Checked fact f1.)
- Among 156 fixed startup/runtime bugs, Only 15 had accompanying tests (§3 statistics). Identification used changed-file paths followed by manual checking, not a ROS-wide audit. (Checked fact f2.)

## Methods and limits
- Importer reading: §3 statistics and limitations; no code or containers executed.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Of 219 fixes, 141 affect a single file (§3). Small edits do not establish diagnosis or automated repair. ^f3
- **Dot draft; not sampled in this import.** Reclassification of 30 bugs found bug-level accuracy of 80% versus label-level accuracy of 97% (§3). Units differ. ^f4

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2404.03629) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

