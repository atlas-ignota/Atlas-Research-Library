---
type: source
kind: paper
title: "Beyond Task Reward: A Controller-Restriction Protocol for Evaluating Embodiment-Dependent Competence"
author: ["Zhang, Siyuan"]
issued: 2026-10-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.07629"
arxiv: "2610.07629"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Beyond Task Reward: A Controller-Restriction Protocol for Evaluating Embodiment-Dependent Competence

## Provenance

Imported from the dot draft `Beyond Task Reward - Protocol-Specific Competence Is Not Demonstrated Buildability.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read full main text and acknowledgment; code and preregistration artifacts not verified. Single-author preprint, three simulated soft-robot tasks, no hardware. Author discloses AI-assisted analysis and drafting and claims numerical verification. Small run counts limit inference.

## Facts

- Section IV analyzes "874" morphologies, but independent units are evolutionary runs, not individual designs sharing ancestry. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Section VII-A states "Neither pre-registered endpoint is met": multi-objective search won three of five runs versus a four-win requirement and failed task-reward non-inferiority. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Zhang: Author recommends reporting competence profiles across declared controller families, environments, tasks and search budgets. Rankings change substantially between reasonable families; reliability within one protocol is not validity across protocols. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered full main text and acknowledgment; code and preregistration artifacts not verified. Single-author preprint, three simulated soft-robot tasks, no hardware. Author discloses AI-assisted analysis and drafting and claims numerical verification. Small run counts limit inference.

Section IV analyzes 874 morphologies, but independent units are evolutionary runs, not individual designs sharing ancestry.

Section VII-A states Neither pre-registered endpoint is met: multi-objective search won three of five runs versus a four-win requirement and failed task-reward non-inferiority.

Author recommends reporting competence profiles across declared controller families, environments, tasks and search budgets. Rankings change substantially between reasonable families; reliability within one protocol is not validity across protocols.

Exploratory post-search screening transfers improvement to a restricted held-out family in six of eight eligible runs; no Carrier run offered a choice. This is weaker than preregistered design improvement. Retraining can alter task reward.

useful warning against treating residual open-loop performance as a verified fraction of embodied intelligence, robustness or real-world manufacturability.

Keep simulation, physical demonstrations, sustained operation, and independently validated safety separate. A useful next evaluation would measure complete workflows, intervention requirements, environmental transfer, and consequences of failures alongside successful task completion.

## Key numbers

- Section IV analyzes "874" morphologies, but independent units are evolutionary runs, not individual designs sharing ancestry. (Facts ^f1)

- Section VII-A states "Neither pre-registered endpoint is met": multi-objective search won three of five runs versus a four-win requirement and failed task-reward non-inferiority. (Facts ^f2)

## Methods and limits

Exploratory post-search screening transfers improvement to a restricted held-out family in six of eight eligible runs; no Carrier run offered a choice. This is weaker than preregistered design improvement. Retraining can alter task reward.

Analyst: useful warning against treating residual open-loop performance as a verified fraction of embodied intelligence, robustness or real-world manufacturability.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://arxiv.org/html/2610.07629v1). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

