---
type: "source"
kind: "paper"
title: "Learning Robot Policies for Whole-Body Mobility Assistance via Dynamic Human Motion Generation"
author: ["Ban, Shikun", "Nagai, Shohei", "Song, Qingyang", "Wan, Hanxi", "Zhao, Eric", "Wang, Thomas", "Erickson, Zackory"]
issued: 2026-10-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.17750"
arxiv: "2610.17750"
accessed: "2026-10-15"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Learning Robot Policies for Whole-Body Mobility Assistance via Dynamic Human Motion Generation

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Carnegie Mellon Robotics Institute and Intuitive Autonomy. Developers evaluate own assistive robot framework.

## Facts

- Simulation evaluation uses five groups of 60 cases/task: final success 95.7% sit-to-stand, 74.0% lift-and-transfer . Source text: "five groups of 60" (IV-B1/TableII). source edition 2026-10-13; original documented statement; checked 2026-10-15. ^c2i-20261015-080-f1
- Deployment involves one able-bodied human participant, excluded from motion-capture and fine-tuning data (IV-C). Source text: "one able-bodied human participant" (IV-C). source edition 2026-10-13; original documented statement; checked 2026-10-15. ^c2i-20261015-080-f2

## Views

Authors present simulated humans as a scalable route to close-contact assistance. Promising adaptation demonstration; not clinical safety, caregiver replacement or robust recovery evidence. ^c2i-20261015-080-v1

## Summary

Task-completion thresholds concern posture/contact, not injury, comfort or force safety. Reduced speed, command clipping, supervision and emergency stop constrain physical trials. No real-world success-rate denominator or impaired-user trial is reported.

Motion priors derive from six people, twelve demonstrations/task. Simulated capability is torque scaling, not validated impairment physiology. Separate per-variant realism discriminators complicate cross-variant score comparison. Successful-only demonstrations limit recovery coverage; human policy is not designed for out-of-distribution robot behavior. Library note: distinguish physically embodied progress from safe deployment across vulnerable users and unanticipated interactions.

## Key numbers

- Simulation evaluation uses five groups of 60 cases/task: final success 95.7% sit-to-stand, 74.0% lift-and-transfer . (IV-B1/TableII).

## Methods and limits

Dot reading record: Read main text/tables; figures, videos and code uninspected. CMU/Intuitive Autonomy preprint, company-supported. Developers evaluate their own assistance platform.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main text/tables; figures, videos and code uninspected. CMU/Intuitive Autonomy preprint, company-supported. Developers evaluate their own assistance platform.

Bibliography helper did not complete successfully for this identifier; page/draft fields remain provisional. Retraction status was not independently established when the helper could not supply it.

## Versions and access

- https://arxiv.org/html/2610.17750v1

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2610.17750\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Ban, Shikun","Nagai, Shohei","Song, Qingyang","Wan, Hanxi","Zhao, Eric","Wang, Thomas","Erickson, Zackory"]. Previous issued: "2026-10-13". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
