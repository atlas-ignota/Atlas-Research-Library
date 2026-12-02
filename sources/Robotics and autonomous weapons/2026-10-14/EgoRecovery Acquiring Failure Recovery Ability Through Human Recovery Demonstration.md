---
type: "source"
kind: "paper"
title: "EgoRecovery: Acquiring Failure Recovery Ability Through Human Recovery Demonstration"
author: ["Ge, Zuhao","Zhou, Yuchen","Zhou, Weitao","Li, Minglei","Li, Xinyu","Wu, Chao","Zhao, Hanwen","Wang, Haotian","Wu, Zuxuan","Jia, Xiaosong","Jiang, Yu-Gang"]
issued: "2026-07-22"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.19745"
arxiv: "2607.19745"
accessed: "2026-10-14"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# EgoRecovery: Acquiring Failure Recovery Ability Through Human Recovery Demonstration

## Provenance

Imported from `dot 2026-10-14/EgoRecovery - Human Data Augments Rather Than Replaces Robot Recovery Grounding.md`. Two quoted fact blocks were checked against [arXiv v2 HTML; helper first-issued July 22, 2026; draft July 23 revision date not separately established.](https://arxiv.org/html/2607.19745v2). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- Four tabletop tasks use twenty common starts per task and regime, with test failures from the "same recovery family" as robot recovery data (§4.2). EgoRecovery records 68/80 recoveries versus 57/80 for matched-data direct mixing (Appendix I, Table 6). As of v2 accessed October 14, 2026; original author-controlled closed-loop experiment. ^f1

- Each reported model is trained with a "single seed" (Appendix H); Wilson intervals pool eighty rollouts per regime (Appendices B/I), measuring rollout uncertainty rather than between-training-run variation. As of v2 accessed October 14, 2026; original experimental disclosure. ^f2

## Views

Attributed to Ge, Zuhao; Zhou, Yuchen; Zhou, Weitao; Li, Minglei; Li, Xinyu; Wu, Chao; Zhao, Hanwen; Wang, Haotian; Wu, Zuxuan; Jia, Xiaosong; Jiang, Yu-Gang. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors support sharing a magnitude-only corrective representation with a learned gate while retaining robot action grounding. Removing robot recovery leaves 7/80 successes; more human clips cannot fully replace that grounding. Useful evidence for cheaper recovery training, not unrestricted skill transfer.

Library inference: gate-boundary alignment on selected demonstrations is not a field false-alarm/miss estimate. Completion from staged failures does not establish hazard-free recovery, resilience to service loss, or long-duration unattended operation. ^v1

## Summary

Ge and colleagues propose EgoRecovery, which uses egocentric human recovery demonstrations to supplement robot recovery training. The method shares a compact corrective-intent representation while leaving executable action directions and contact behavior grounded in robot data. A learned recovery gate determines when that shared representation should modulate the policy. The baseline using direct human-data mixing receives the same demonstration budget and backbone, making the representation and gating comparison useful.

Closed-loop tests cover four tabletop tasks and twenty common starts per task in each initial-state regime. Test failures vary configurations within recovery families represented in training. EgoRecovery completes 68 of 80 recovery rollouts, compared with 57 of 80 for matched direct mixing. Human recovery collection averages 516.5 valid episodes per operator-hour, versus 49 for robot collection, including setup, resets, synchronization, and discarded attempts. Human demonstrations alone do not substitute for robot recovery grounding: the corresponding ablation yields seven successes in eighty recovery starts.

The experiments show cheaper recovery supervision and improved completion within selected task families. Every reported model uses one training seed, so pooled Wilson intervals omit training variability. Rollouts can retry but are capped at five minutes, with resets ending the attempt. Gate-alignment measurements on selected demonstrations are not deployment false-alarm estimates. The results do not establish unfamiliar-failure transfer, hazard-free recovery, or long-duration unattended operation.

## Key numbers

- Four tasks × 20 starts = 80 rollouts per regime; 68/80 EgoRecovery successes vs 57/80 direct-mixing successes (§4.2; Appendix I, Table 6).
- One training seed per reported model (Appendix H).

## Methods and limits

- Shared staged failure families and fixed starts; task completion differs from safety.
- Single training seed; pooled Wilson intervals cover rollout uncertainty only.
- Five-minute limit; retries allowed but resets terminate; throughput protocol includes overhead.

## Source check

- Both fact blocks hold; shortened seed quote to exact contiguous “single seed”.
- Bib first-issued 2026-07-22 takes precedence over draft date; exact reading edition remains v2.
- Throughput table is Table 2 in v2, not Table 1 as draft f3 states. Appendix E includes setup, resets, synchronization and discarded attempts.
- Removing robot recovery leaves 7/80 successes; robot action grounding remains necessary in these tests.
