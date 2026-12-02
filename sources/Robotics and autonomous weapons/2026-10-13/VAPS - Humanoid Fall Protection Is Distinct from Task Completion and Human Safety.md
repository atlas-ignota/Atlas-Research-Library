---
type: "source"
kind: "paper"
title: "Continue, Abort, or Fall: Viability-Aware Policy Selection (VAPS) for Safe Humanoid Acrobatics"
author: ["Ju, Siwei","Liu, Lu","Peters, Jan","Arenz, Oleg"]
issued: "2026-10-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.01397"
arxiv: "2610.01397"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies","Robot recovery skills, rollback and human assistance","Learned humanoid safety monitors and fallback validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Continue, Abort, or Fall: Viability-Aware Policy Selection (VAPS) for Safe Humanoid Acrobatics

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. The importer checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary metadata and selected methods, quoted passages and surrounding qualification; no replication, code audit or complete reference check. Editions/copies: [arXiv edition](https://arxiv.org/html/2610.01397).

**Who is behind it.** Ju, Liu, Peters and Arenz evaluate their own humanoid-control hierarchy in simulation and small hardware experiments. The draft records Darmstadt/RIG/LimX ties and NVIDIA hardware support; these were not independently audited.

## Facts

- The hierarchy can escalate from nominal to abort to protective fall, with irreversible transitions within a maneuver. Exact excerpt: "irreversible within one maneuver" ([§III-C](https://arxiv.org/html/2610.01397)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Hardware evaluation adjusted the nominal threshold to 0.3 and reports 15 successes across 18 routes with different specialist objectives; this is not 15 completed flips. Exact excerpt: "induce more frequent handoffs" ([§IV-C](https://arxiv.org/html/2610.01397)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- The authors argue multiple policy-conditioned backups can provide less damaging responses to failure; support is limited to their simulations and small tests. No quantitative confidence level was stated in the passages examined. ^v1
- Importer assessment: route-specific success must be reported separately from nominal completion and safety around people. This is an importer inference. ^v2

## Summary

VAPS separates three possible responses to a failing humanoid maneuver: continue the nominal action, abort to a stabilizing behavior, or route to a protective fall. It uses policy-conditioned viability predictions rather than assuming a single backup works from every state. The hierarchy can escalate further if an abort becomes untenable, and its transitions are irreversible within a maneuver. That design makes the outcome being optimized explicit: a successful fallback may protect the robot while giving up on the original acrobatic task. The hardware results also require careful interpretation. The nominal prediction threshold was adjusted to create more handoffs, and the reported 15 successes across 18 trials combine different route-specific objectives. They are not 15 successful nominal flips. The dot draft reports simulated head-contact reductions and small predictor tests; this import checked the transition rule and hardware threshold/trial context, without replicating the other results. These are promising mechanism demonstrations with limited evidence about rare false alarms, new handoff states or human safety. A protective fall can reduce robot damage while still endangering a nearby person. The work motivates evaluating task completion, robot preservation and bystander harm as separate endpoints. It also makes clear why a hardware operating threshold and its tested disturbance distribution must accompany a claimed safety performance figure.

## Key numbers

- Hardware evaluation adjusted the nominal threshold to 0.3 and reports 15 successes across 18 routes with different specialist objectives; this is not 15 completed flips. (§IV-C; see Facts.)

## Methods and limits

Developer simulation comparisons and 18 selected hardware hierarchy trials. Checked irreversible escalation and changed hardware threshold; no rare-failure estimate or replication.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary metadata and selected methods, quoted passages and surrounding qualification; no replication, code audit or complete reference check. A subsequent helper retry verified the bibliography and retraction status. Its first-publication date is kept separate from the edition read in the cited passages.
