---
type: source
kind: paper
title: "Reinforcement Learning for Real-Time Vision-Language-Action Policies"
author: ["Dong, Perry","Hung, Kuo-Han","Sadigh, Dorsa","Finn, Chelsea"]
issued: 2026-09-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.18207"
arxiv: "2609.18207"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Real-time robot inference and network delay"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Reinforcement Learning for Real-Time Vision-Language-Action Policies

## Provenance

Imported from the dot draft `Real-Time EXPO-FT - Latency-Aware Adaptation Improves Narrow Tasks but Resets Remain Human.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read main paper and experimental appendices. Stanford developer preprint, supported by NSF, RAI Institute and ONR; promising physical results without independent replication.

## Facts

- Table I: four tasks, 30 trials each; mean success rises from 12.5/30 to 29/30, versus 25/30 for EXPO-FT with RTC. Training capped at "10 minutes of online data". (Original-source statement; as published, checked 2026-10-14.) ^f1

- §VI: "a human provides environment resets"; intervention-free rollouts do not mean human-free training workflows. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Dong: Dong and coauthors attribute gains to fast action edits using fresh observations alongside slower VLA proposals. Moderate experimental support for latency-aware control, not general-purpose autonomy. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered main paper and experimental appendices. Stanford developer preprint, supported by NSF, RAI Institute and ONR; promising physical results without independent replication.

Table I: four tasks, 30 trials each; mean success rises from 12.5/30 to 29/30, versus 25/30 for EXPO-FT with RTC. Training capped at 10 minutes of online data.

§VI: a human provides environment resets; intervention-free rollouts do not mean human-free training workflows.

Authors attribute gains to fast action edits using fresh observations alongside slower VLA proposals. Moderate experimental support for latency-aware control, not general-purpose autonomy.

Task-specific demonstrations, supervised initialization and reward detectors precede online learning. Three physical tasks inject additional latency; simulation uses state-based flow policies, not VLAs. Training can stop when a policy reaches 30/30, complicating uncertainty interpretation. No long-horizon occupational deployment or cost evaluation.

count setup, reset labor, compute and sustained reliability alongside interaction minutes.

Keep simulation, physical demonstrations, sustained operation, and independently validated safety separate. A useful next evaluation would measure complete workflows, intervention requirements, environmental transfer, and consequences of failures alongside successful task completion.

## Key numbers

- Table I: four tasks, 30 trials each; mean success rises from 12.5/30 to 29/30, versus 25/30 for EXPO-FT with RTC. Training capped at "10 minutes of online data". (Facts ^f1)

- §VI: "a human provides environment resets"; intervention-free rollouts do not mean human-free training workflows. (Facts ^f2)

## Methods and limits

Task-specific demonstrations, supervised initialization and reward detectors precede online learning. Three physical tasks inject additional latency; simulation uses state-based flow policies, not VLAs. Training can stop when a policy reaches 30/30, complicating uncertainty interpretation. No long-horizon occupational deployment or cost evaluation.

Analyst: count setup, reset labor, compute and sustained reliability alongside interaction minutes.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://arxiv.org/html/2609.18207v1). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

