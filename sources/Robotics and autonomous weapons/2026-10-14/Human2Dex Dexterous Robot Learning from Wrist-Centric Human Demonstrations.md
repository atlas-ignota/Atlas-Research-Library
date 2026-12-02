---
type: "source"
kind: "paper"
title: "Human2Dex: Dexterous Robot Learning from Wrist-Centric Human Demonstrations"
author: ["Zhang, Jiachen","Li, Yuanyuan","Luo, Shaqi"]
issued: "2026-10-09"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.13119v1"
arxiv: "2610.13119"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot capabilities and production outlook"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Human2Dex: Dexterous Robot Learning from Wrist-Centric Human Demonstrations

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Human2Dex v1: shared-corpus setup, TableI, physical evaluation protocol, limitations/conclusion.

## Provenance
Human2Dex v1 preprint, read through the shared corpus, policy setup, physical evaluation and stated limitations.

## Who is behind it
Developer-authored BAAI preprint. The reported physical trials are useful task evidence; code, videos and independent reproduction were not examined.

## Facts
- Training uses "1, 899 quality-controlled base episodes"; rendered variants of an episode stay within the same split (§IV-B; October 2026; original corpus design). ^f1
- Each hand–task pair has a "separate policy" with embodiment-specific retargeted supervision (Table I; original method); full-system pooled success is 109/120 for Linker O6 and 97/120 for Wuji on the tested tasks. ^f2

## Views
- The authors favor reusing wrist-centric human demonstrations across robot embodiments while acknowledging that no robot-demonstration baseline establishes relative sample efficiency. ^v1

## Summary
Human2Dex provides a shared human-demonstration interface and converts its information into robot-specific observations and executable action supervision. The source distinguishes reuse of the original human corpus from reuse of a single control policy. Both hands share episode groups, appearance variants and high-level observation semantics, but their actions, normalization, retargeting and trained checkpoints differ. Table I evaluates separate policies for every hand-task pair. The physical experiment therefore demonstrates a pipeline for constructing multiple controllers from common demonstrations, rather than a universal policy that can be placed on an arbitrary hand. Evaluation uses a fixed task collection, reset ranges and terminal criteria; pooling successful trials summarizes these configurations without estimating success on an unseen-task population. The compared system variants also change representation and adaptation components together. Their ranking supports the integrated design more directly than it identifies the isolated effect of each ingredient. The authors acknowledge the absence of a robot-demonstration comparator, leaving direct data-efficiency comparisons unresolved. It should preserve the distinction among shared demonstrations, embodiment-specific supervision, task-specific policies and physical generalization. Independent tests across new objects, viewpoints, tasks and morphologies would be needed before extrapolating to broad removal of robotics data bottlenecks.

## Key numbers
- 1,899 base episodes (§IV-B; f1).
- 109/120 O6 and 97/120 Wuji successes on fixed tasks (Table I; f2).

## Methods and limits
Developer physical experiment; separate policies, fixed resets, limited tasks, integrated component changes and no robot-demonstration baseline.
