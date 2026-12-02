---
type: "source"
kind: "paper"
title: "Rethinking Backdoor Repair Evaluation: Distinguishing Aggregate Clean Utility from Benign Performance Preservation"
author:
  - "Song, Baogang"
  - "Song, Changtian"
  - "Chen, Jian"
  - "He, Fan"
  - "Zhou, Junwei"
  - "Xiang, Jianwen"
  - "Zhao, Dongdong"
issued: "2026-09-22"
publisher: "arXiv"
arxiv: "2609.25579"
link: "http://arxiv.org/abs/2609.25579"
license: "arXiv perpetual non-exclusive"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Backdoor removal and behavioral recovery"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2609.25579v1"
---

# Rethinking Backdoor Repair Evaluation: Distinguishing Aggregate Clean Utility from Benign Performance Preservation

## Provenance
Read arXiv v1 methods, results and structured HTML tables. The unrendered Figure 1 run-level interval in the dot draft is replaced with Table I’s checked mean worst-class loss. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Wuhan University of Technology School of Artificial Intelligence authors Song and colleagues; support from Hubei Province Major Science and Technology Innovation Program grant 2024BAA011. Authors study evaluation practice and run their own classifier repair experiments; artifacts not inspected.

## Facts
- CIFAR-100/Input-Aware/D3 has mean ASR0.05%, aggregate clean-accuracy change+0.72 pp and mean worst-class preservation loss 25.00 pp. Exact excerpt: "Overall Clean Accuracy aggregates performance across classes" (Abstract; Table I, CIFAR-100/Input-Aware/D3 column, ASR/ΔACC/Dmax rows).  As of 2026-09-22 v1. Original classifier experiment; row/column alignment checked in the HTML table. The Figure 1 run-level interval was not visually checked and is omitted. ^f1
- Each primary dataset/architecture/attack/target configuration uses one fixed compromised checkpoint; three repair repetitions each use 5% trusted training data. Exact excerpt: "we use a single fixed backdoored model" (§IV-B Repair Protocol; AppendixA).  As of 2026-09-22 v1. Original experiment protocol; three repetitions are not independent compromise generation. ^f2
- Representative states maximize clean accuracy subject to ASR≤0.10; means include only qualifying repetitions and no qualifying repetition is reported NQ. Exact excerpt: "Condition-level results are averaged over the repetitions with qualified representative states." (§IV-C Representative Repair State Selection).  As of 2026-09-22 v1. Original selection rule, not unconditional repair-success probability. ^f3
- ASR excludes test samples whose true label equals the attack target. Exact excerpt: "ASR is computed over test samples whose ground-truth labels differ from the designated attack target." (AppendixA Experimental Protocol).  As of 2026-09-22 v1. Original evaluation denominator definition; numeric denominator not derived. ^f4

## Views
- Song and colleagues: Attack suppression, overall clean utility and preservation of class-wise benign behavior should be reported separately; aggregate utility can dilute local loss or compensate it with gains elsewhere. (§III and Conclusion). ^v1

## Summary
The study asks whether standard backdoor-repair evaluation hides damage to previously available benign behavior. It compares pre- and post-repair class performance, adding worst-class and upper-tail preservation loss to attack success and overall clean accuracy. In image classifiers, near-zero attack success and an aggregate accuracy improvement can coexist with large losses on selected classes. Comparisons share fixed compromised checkpoints and trusted repair subsets across methods. Representative repair states are chosen using conventional attack-success and accuracy criteria before preservation metrics are evaluated. This design demonstrates a metric blind spot, while conditional averaging over only qualified repairs means reported means do not describe unconditional restoration success. The result is bounded to tested classifier data, attacks and methods.

For CIFAR-100 with Input-Aware backdoor and D3 repair, the aligned table reports 0.05% attack success, a 0.72 percentage-point increase in aggregate clean accuracy, and a 25.00 percentage-point mean worst-class loss (Table I). Each primary configuration shares one backdoored checkpoint across repair methods and repetitions (§IV-B). Reported condition means include only repetitions with a qualifying state (§IV-C), and ASR excludes target-labelled examples (Appendix A). Those choices matter for both uncertainty and denominator interpretation. The study demonstrates a preservation metric problem, without establishing unconditional repair reliability or removing all possible backdoors.

## Key numbers
- CIFAR-100/Input-Aware/D3 has mean ASR0.05%, aggregate clean-accuracy change+0.72 pp and mean worst-class preservation loss 25.00 pp. (Abstract; Table I, CIFAR-100/Input-Aware/D3 column, ASR/ΔACC/Dmax rows).
- Each primary dataset/architecture/attack/target configuration uses one fixed compromised checkpoint; three repair repetitions each use 5% trusted training data. (§IV-B Repair Protocol; AppendixA).
- Representative states maximize clean accuracy subject to ASR≤0.10; means include only qualifying repetitions and no qualifying repetition is reported NQ. (§IV-C Representative Repair State Selection).

## Methods and limits
- Image classification; shared fixed backdoored checkpoints; selected repair repetitions and conditional qualified-state averages. No unknown-trigger eradication, LLM restoration or deployed recovery. Figure 1 run-level 24-26 pp interval was not visually verified and should be omitted/replaced by checked Table I values.

## 2026-11-06 — codex-1 — gpt-6

Archived Backdoor Repair Evaluation - Aggregate Utility and Class Losses - Full text from https://arxiv.org/html/2609.25579v1. Preserved the source note's exact arXiv read edition, all supplied sections, references and appendices. Figures are represented by their original captions; graphics are omitted. The full text's Converter notes document reproduction basis, conversion and limits. Existing Summary, Key numbers and Methods and limits are retained. This completes the earlier wanted/deferred reproduction status. ^ft-c1-20261106
