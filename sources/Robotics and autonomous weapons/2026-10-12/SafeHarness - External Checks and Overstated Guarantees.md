---
type: source
kind: paper
title: "Coding Agents with Harness for Safe Robot Control"
author: ["Xu, Bingxin", "Shang, Yuzhang", "Dong, Zhen", "Ferrara, Emilio"]
issued: 2026-09-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.20822"
accessed: "2026-10-12"
tier: 2
arxiv: "2609.20822"
version-read: "v1"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/SafeHarness - External Checks and Overstated Guarantees.md"
csl-type: preprint
---

# Coding Agents with an Obstacle-Aware Harness for Safe Robot Manipulation

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: §4/4.1 and Table 1

**Who is behind it.** Named authors or publisher reporting the work described; the inspected passages provide the evidence. Additional affiliations and funding were not independently checked.

## Facts

- SafeLIBERO evaluates 32 tasks with 10 seeds per task using an unchanged agent loop and frozen policy. "10 seeds/task" (§4). As of 2026-09-17. Original source account. [Source](https://arxiv.org/html/2609.20822v1). ^f1
- Reported task success is 71.9% and collision avoidance 87.5%; the safety proxy is obstacle displacement beyond 1 mm. "task success rate" (§4.1). As of 2026-09-17. Original source account. [Source](https://arxiv.org/html/2609.20822v1). ^f2

## Views

- The supplied draft attributes the following assessment to the named source authors: Bingxin Xu and colleagues attribute failures partly to planning and context drift and propose an external harness to constrain robot actions. The draft treats the evidence as support for a bundled intervention, not a universal deployment guarantee. This attribution was not resampled in this pass. [Source](https://arxiv.org/html/2609.20822v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

Authors evaluate 32 simulated tasks with 10 seeds/task (§4), adding route verification and contact-side selection around an unchanged coding agent and frozen policy. Table 1 reports 71.9% task success and 87.5% collision avoidance. Safety means the obstacle never moves more than 1 mm (§4.1), not absence of contact, injury or all hazards. Joint safe-success rate is unreported. Introduction says avoidance is guaranteed throughout the task, but §4.2 acknowledges collisions in approximately one-eighth of episodes. The limited geometric check is not a deployment guarantee. OpenVLA’s Table 1 average collision avoidance is 5.7%, inconsistent with its four displayed suite rates, whose arithmetic mean is 11.325%. Authors attribute failures to planning and context drift. Harness comparisons support a bundled intervention; they do not isolate context length, perception, or each component causally. The draft analyst assesses that external checks are promising, but boxes can omit obstacles, so the limitations section’s claim that grounding errors yield rejection rather than collision is not generally established. Reconcile before reuse. USC/UCF/UCSB author preprint; creators evaluate their method.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Only the identified source passages were sampled; no code, underlying data or independent replication was checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Verified 32-task setup, displacement proxy and reported success/avoidance averages.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.
