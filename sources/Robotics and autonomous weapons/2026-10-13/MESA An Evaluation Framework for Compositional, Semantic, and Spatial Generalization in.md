---
type: "source"
kind: "paper"
title: "MESA: An Evaluation Framework for Compositional, Semantic, and Spatial Generalization in Robotics"
author: ["Wilcox, Albert","Chang, Frank","Nguyen, Nhi","Chakraborty, Aishani","Collins, Jeremy A.","Saxena, Vaibhav","Joffe, Benjamin","Karamcheti, Siddharth","Garg, Animesh"]
issued: "2026"
publisher: "CoRL / Georgia Institute of Technology"
link: "https://www.pair.toronto.edu/MESA/static/pdfs/draft.pdf"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot policy evaluation","Validity of AI behavioural and social evaluations"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MESA: An Evaluation Framework for Compositional, Semantic, and Spatial Generalization in Robotics

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read main paper and evaluation/statistical appendix E.5–E.6; code and remaining appendices not audited. Project-hosted draft; day and arXiv identifier unavailable. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Georgia Tech benchmark authors. Controlled simulation design; claims of real-world relevance remain preliminary.

## Facts

- Each policy is evaluated for 50 rollouts per task using shared initial configurations. "50 rollouts for each task" (Appendix E.5, printed p.47). As of 2026; original. [Source checked](https://www.pair.toronto.edu/MESA/static/pdfs/draft.pdf). ^f1
- Uncertainty captures rollout variation rather than training-seed or task-selection variation. "single trained checkpoint per method" (Appendix E.6, printed p.48). As of 2026; original. [Source checked](https://www.pair.toronto.edu/MESA/static/pdfs/draft.pdf). ^f2

## Views

- Wilcox and colleagues propose spatial, instance, category and compositional splits. Sensible diagnostics; most tasks remain tabletop pick-and-place or simple articulated manipulation. ^v1

- Dot reader assessment: language-following rate conditions on completing the intended or a distractor task; it excludes failures completing neither. It cannot fully separate grounding from execution failure. Real-world ranking comparisons use differently trained checkpoints and human preference scores, not matched deployment success probabilities. Statistical tests are uncorrected for multiple comparisons. Fixed-compute auxiliary-data results do not establish that diversity generally fails to help. ^v2

## Summary

MESA proposes an evaluation framework that separates spatial configuration, object-instance, object-category and subtask-composition shifts in robotic manipulation. Its controlled suites aim to explain where policies fail rather than reporting only a pooled success rate. The project includes single-arm and bimanual settings and a task-generation pipeline. Most tasks remain tabletop pick-and-place or simple articulated-object manipulation, making the benchmark useful for particular generalization questions without representing the full range of physical deployment demands.

Each policy is tested on 50 rollouts per task. Methods share starting configurations, supporting paired comparisons and reducing imbalance from initial states. The reported uncertainty captures rollout variation around one trained checkpoint per method, excluding training-seed and task-selection variation. Paired McNemar tests are uncorrected for multiple comparisons. Real-trained checkpoints achieved success too low for reliable ranking in the simulation evaluation, limiting the strength of the proposed bridge to real-world performance.

The language-following metric conditions on completing either the intended task or a distractor task. Failures completing neither are excluded, so it cannot fully separate grounding errors from execution failures. Real-world ranking comparisons also combine differently trained checkpoints with human preference scores rather than matched deployment success probabilities. The main contribution is diagnostic experimental design. Simulated completion, conditional instruction-following and fixed-compute auxiliary-data comparisons should inform capability forecasts without becoming safety certification or broad claims that more diverse data cannot help.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Each policy is evaluated for 50 rollouts per task using shared initial configurations. (Appendix E.5, printed p.47; see Facts).

## Methods and limits

Paired simulation comparisons; uncorrected McNemar tests; one checkpoint per method. Authors propose spatial, instance, category and compositional splits. Sensible diagnostics; most tasks remain tabletop pick-and-place or simple articulated manipulation.

Analyst: language-following rate conditions on completing the intended or a distractor task; it excludes failures completing neither. It cannot fully separate grounding from execution failure. Real-world ranking comparisons use differently trained checkpoints and human preference scores, not matched deployment success probabilities. Statistical tests are uncorrected for multiple comparisons. Fixed-compute auxiliary-data results do not establish that diversity generally fails to help.
