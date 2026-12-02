---
type: "source"
kind: "paper"
title: "Measuring Asset and Scene Reconstruction Effects in Real-to-Sim Robot Evaluation"
author: ["Verma, Sanya","Cilio, Luca","Christodoulou, Velissarios","Fermelis, Tyler","Ng, Qi Ting","Chung, Rachel","Liang, Sofia"]
issued: "2026-09-30"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.00731v2"
arxiv: "2610.00731"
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

# Measuring Asset and Scene Reconstruction Effects in Real-to-Sim Robot Evaluation

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Exactv2HTML:setup,Table4results,limitationsandfunding;originalrealtrialdata/codeunread.

## Provenance
Real-to-sim reconstruction evaluation v2, checked in its October 2 revision.

## Who is behind it
Kaedim authors evaluate their reconstruction pipeline and paid Robocurve for hardware trials. Robocurve retained real-trial methodology/scoring control, but commissioning and payment preclude treating the study as independently funded endorsement.

## Facts
- Mean "score error" falls from 17.54 to 6.97 percentage points; paired improvement is 10.56 points, 95% interval [5.03, 17.11] (§5/Table 4; v2 October 2026; original experiment). Correlation differences are not statistically resolved. ^f1
- Changes concern the "pipeline as a whole", jointly altering geometry, texture, metric scale, physics and scene (§6; original limitation). ^f2

## Views
- The authors infer that richer reconstruction can improve agreement with hardware scores in this experiment, without isolating which reconstruction component causes the improvement. ^v1

## Summary
The study compares two simulated reconstructions against real robot task scores. The authored pipeline combines more detailed object and scene reconstruction with assigned physical parameters and metric scale; the default follows a simpler open-source-style recipe. Results are evaluated across ten task-policy cells, using a real-trial reference graded by an outside evaluator commissioned by the authors' employer. Mean score error and progress disagreement favor the authored reconstruction. The correlation estimate is also higher, but its paired uncertainty does not establish a resolved difference, and neither does the failure-stage disagreement comparison. These outcomes should remain separate rather than being compressed into a claim that every measure confirms better simulation. The experiment changes multiple reconstruction properties together. It therefore supports the bundle under the tested setup without identifying whether geometry, scale, physics or scene context drives the gain. Partial-credit task scores also differ from binary task completion, and agreement in one setup does not establish universal simulator validity. Independent pipelines, more policies and tasks, consistent grading and controlled changes to individual components would help establish transfer. The paid external hardware evaluation improves the documented procedure but should remain distinct from independent financial or methodological replication of the whole study.

## Key numbers
- Score error 17.54 to 6.97 points; paired gain 10.56 [5.03, 17.11] (§5/Table 4; f1).

## Methods and limits
One setup and ten cells; bundled reconstruction changes; partial-credit scoring; different real/sim graders; external evaluator commissioned by vendor.
