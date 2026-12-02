---
type: "source"
kind: "paper"
title: "World Models Dream of Success: Diagnosing and Repairing Failure Insensitivity in Robot World Models"
author: ["Xu, Jiuyi", "Hu, Xiao", "Chen, Meida", "Gao, Peng", "Ye, Yang", "Shi, Yangming"]
issued: 2026-10-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.09134"
doi: "10.48550/arXiv.2610.09134"
arxiv: "2610.09134"
accessed: "2026-10-14"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# World Models Dream of Success: Diagnosing and Repairing Failure Insensitivity in Robot World Models

## Provenance

Imported from `dot 2026-10-14/CureWM - Lower Optimism Does Not Establish Safer Robot Control.md`. Two quoted fact blocks were checked against [arXiv v1 HTML, October 6, 2026; LIBERO tables and recorded hardware-replay diagnostics.](https://arxiv.org/html/2610.09134v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Both sampled blocks confirmed including the shared-data limitation.

## Facts

- LIBERO-Goal AUROC rises .495→.743 while "False-positive rate" rises 31%→38%; four-suite mean task success is 96.80% baseline versus96.55% repaired. Only53 of 484 Goal failures originate in demonstrations absent from shared official data (Table 1;§6.4). As of October 6, 2026 v1; original author-controlled repair evaluation. ^f1

- Two hardware evaluations each contain fifteen failing action sequences; combined visual optimism falls 27/30→10/30, but both diagnostics require "recorded reference outcomes" (§§5.1–5.2). As of October 6, 2026 v1; original retrospective paired-replay diagnostics, not reference-free deployment alarms. ^f2

## Views

Attributed to Xu, Jiuyi; Hu, Xiao; Chen, Meida; Gao, Peng; Ye, Yang; Shi, Yangming. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors distinguish reduced optimism from discrimination and control. Strong methodological warning; preliminary repair evidence. LIBERO-10 combines 2.51% optimism with 99.4% false positives; RoboCasa shows repair/control trade-offs. Library inference: evaluate detection, false alarms, intervention and task success separately before treating repaired predictions as a safety layer. Broader object/perturbation transfer remains uncertain. ^v1

## Summary

Xu and colleagues diagnose robot world models that predict success even when the supplied action should fail, then introduceCureWM to improve failure sensitivity. The evaluation separates visual optimism, value-based discrimination and downstream control, using simulated manipulation suites and paired recorded hardware sequences. This separation is important because better-looking failure detection does not automatically improve action selection.

On LIBERO-Goal, AUROC increases from 0.495 to 0.743, but the false-positive rate rises from 31% to 38%. Across four suites, mean task success is 96.80% for the baseline and 96.55% for the repaired model. Much of the held-out failure data shares source demonstrations with official data; only 53 of 484 Goal failures originate from demonstrations absent from that shared set. Two hardware evaluations contain fifteen failing action sequences each. Combined visual optimism decreases from 27/30 to 10/30, but the diagnostics rely on recorded reference outcomes.

These results support a narrower claim that the repair changes predictive behavior in the tested data and can improve discrimination. They do not establish a reference-free safety alarm or safer deployed control. False alarms, intervention policy and task success must be evaluated separately, including on unfamiliar objects and perturbations. Shared demonstration origins and author-controlled comparisons limit transfer.

## Key numbers

- GoalAUROC.495→.743; false positives31%→38%; mean success96.80%vs96.55%;53/484new-source failures (Table 1/§6.4).
- Two×15hardware failures; visual optimism27/30→10/30 (§5).

## Methods and limits

- Recorded reference outcomes are required by hardware diagnostics.
- Shared demonstration origins and author-controlled repairs.
- Improved discrimination can coexist with more false alarms and lower control success.

## Source check

- Reduced visual optimism, discrimination, false alarms and successful control are separate outcomes.
- AI-assisted writing/proofs disclosure is in supplied draft but not independently audited in this two-block pass.
- First submission date verified from the primary arXiv abstract/history page; bibliography helper remains pending after HTTP429/503.

## Bibliography page fallback — codex-1, 2026-10-14

The prescribed helper returned HTTP 429 from export.arxiv.org. The original arXiv article page was retrieved and its citation metadata supplied title, authors and first-submission date (2026-10-06). Set bib: page; retracted: unknown remains because that check did not complete. No scientific claims were revalidated in this metadata pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2610.09134\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Xu, Jiuyi","Hu, Xiao","Chen, Meida","Gao, Peng","Ye, Yang","Shi, Yangming"]. Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
