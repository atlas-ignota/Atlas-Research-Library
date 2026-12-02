---
type: source
kind: paper
title: "RoboFolDeX: A Physical-World Benchmark for Long-Horizon Robotic Manipulation of Deformable Objects"
author: ["Liu, Chenhuan","Xu, Yi","Wu, Feng","Wang, Hanyang","Kuai, Wenxiao","Ding, Weihao","Wang, Shan","Liu, Yang","Gao, Shuyong","Zhang, Wenqiang"]
issued: 2026-09-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.10243"
arxiv: "2609.10243"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# RoboFolDeX: A Physical-World Benchmark for Long-Horizon Robotic Manipulation of Deformable Objects

## Provenance

Imported from the dot draft `FolDeX - Recovery Data Improves Folding but Transfer Evidence Remains Preliminary.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read full main paper. Fudan/Midea/Carnegie Mellon benchmark-developer preprint; industrial involvement and evaluation-platform ownership warrant independent replication.

## Facts

- Experiments: normally 30 physical trials per garment category; success requires the entire sequence "without human intervention". Four-category recovery augmentation raises reported mean success from 80.75% to 95%. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Supplementary baselines: π0.5 starts from a "pre-flattened garment state"; its 100% success cannot be compared directly with complete-task π0 results. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Liu: Liu and coauthors argue organizing reusable experience may matter more than indiscriminate data scaling. Moderate support for recovery augmentation; weak support for broader cross-embodiment conclusions, reported qualitatively without detailed comparative tables. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered full main paper. Fudan/Midea/Carnegie Mellon benchmark-developer preprint; industrial involvement and evaluation-platform ownership warrant independent replication.

Experiments: normally 30 physical trials per garment category; success requires the entire sequence without human intervention. Four-category recovery augmentation raises reported mean success from 80.75% to 95%.

Supplementary baselines: π0.5 starts from a pre-flattened garment state; its 100% success cannot be compared directly with complete-task π0 results.

Authors argue organizing reusable experience may matter more than indiscriminate data scaling. Moderate support for recovery augmentation; weak support for broader cross-embodiment conclusions, reported qualitatively without detailed comparative tables.

Reported dataset breadth exceeds the evaluated four-garment task family. No confidence intervals or training-seed analysis establish gain precision. Two raters agree before recording quality, but inter-rater reliability is unreported. Missing tactile sensing and controlled resets limit generalization. Human recovery collection costs are not quantified.

compare task boundaries, operator-hours and unsolved-case latency before interpreting near-ceiling success as economic substitution.

Keep simulation, physical demonstrations, sustained operation, and independently validated safety separate. A useful next evaluation would measure complete workflows, intervention requirements, environmental transfer, and consequences of failures alongside successful task completion.

## Key numbers

- Experiments: normally 30 physical trials per garment category; success requires the entire sequence "without human intervention". Four-category recovery augmentation raises reported mean success from 80.75% to 95%. (Facts ^f1)

- Supplementary baselines: π0.5 starts from a "pre-flattened garment state"; its 100% success cannot be compared directly with complete-task π0 results. (Facts ^f2)

## Methods and limits

Reported dataset breadth exceeds the evaluated four-garment task family. No confidence intervals or training-seed analysis establish gain precision. Two raters agree before recording quality, but inter-rater reliability is unreported. Missing tactile sensing and controlled resets limit generalization. Human recovery collection costs are not quantified.

Analyst: compare task boundaries, operator-hours and unsolved-case latency before interpreting near-ceiling success as economic substitution.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://arxiv.org/html/2609.10243v1). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

