---
type: "source"
kind: "paper"
title: "Find Something You Can't Do: Agentic Real-World Reinforcement Learning for Self-Improving VLA Models"
author: ["Fang, Yuan","Li, Zechu","Tong, Haolei","Liu, Puze","Chalvatzaki, Georgia"]
issued: "2026-09-25"
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.32069v2"
arxiv: "2609.32069"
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

# Find Something You Can't Do: Agentic Real-World Reinforcement Learning for Self-Improving VLA Models

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: FIND v2 HTML: abstract, methods III-A/III-C, human-evaluation protocol, TableII; code/videos not examined.

## Provenance
FIND v2 preprint, read in the exact October 1 revision specified by the draft.

## Who is behind it
Academic developers at TU Darmstadt and collaborators; Google.org, DFG and ERC support is stated. This is developer evaluation of a bounded real robot workspace.

## Facts
- Practice chooses tasks from a "predefined library" (§III-A; v2 October 2026; original method); a frozen VLA supplies base actions while residual corrections learn online. ^f1
- Independent evaluation uses "20 human-assessed rollouts" per task, run and checkpoint across eight tasks and five runs, reporting mean success from 55% to 71.9% (§IV-B; original experiment). ^f2

## Views
- The authors argue that scene-conditioned task selection can reduce reset labor by choosing feasible practice from the state left by the previous task. ^v1

## Summary
FIND combines a pretrained vision-language-action policy with a high-level agent that interprets the current scene, selects feasible practice and evaluates outcomes. Rather than restoring a fixed start after every rollout, it exploits tasks whose resulting states can support another attempt. A residual reinforcement-learning policy learns corrections while the underlying VLA remains frozen. This distinction matters for interpreting self-improvement: the system refines an existing repertoire rather than demonstrating arbitrary skill discovery or unrestricted model retraining. Online visual evaluation supplies learning feedback, but the reported main improvement is separately assessed by humans using held-out rollouts excluded from replay and curriculum statistics. The evaluation averages over tasks and multiple runs, giving stronger evidence than a selected online success trace alone. Human labor nevertheless remains. The representative interaction run includes scene-recovery interventions and a finite longest uninterrupted interval; elapsed interaction time should not be relabeled as continuous unattended operation. Removing online reward labels is a narrower achievement than removing every form of human support. The experiment supports a bounded practice loop under compatible workspace and task assumptions. It does not establish recovery from arbitrary failures, transfer to unknown tasks, robot self-repair or autonomous acquisition of a broad physical capability portfolio.

## Key numbers
- Eight tasks, five runs, twenty human-assessed rollouts per task/run/checkpoint; 55% to 71.9% mean success (§IV-B; f2).

## Methods and limits
Developer experiment with frozen base policy, residual learning and predefined compatible tasks. Human recovery and initial task competence remain assumptions.
