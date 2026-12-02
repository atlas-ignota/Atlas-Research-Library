---
type: source
kind: paper
title: "EurekAgent: Agent Environment Engineering is All You Need For Autonomous Scientific Discovery"
author: ["Xin, Amy", "Siow, Jiening", "Wang, Junjie", "Yao, Zijun", "Zhang, Fanjin", "Song, Jian", "Hou, Lei", "Li, Juanzi"]
issued: 2026-06-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.13662"
accessed: "2026-10-12"
tier: 2
arxiv: "2606.13662"
license: "CC BY 4.0"
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/EurekAgent - Narrow Optimization Gains with Selected Tasks and Mixed Baselines.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# EurekAgent: Agent Environment Engineering is All You Need for Autonomous Scientific Discovery

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Metadata, abstract, environment-engineering passages and experimental setup/MLE-Bench subset paragraph.

**Who is behind it.** Tsinghua and Renmin university authors evaluate their own environment design.

## Facts

- All experiments use Claude Code as interface and GLM-5.1 as backbone. "GLM-5.1 as the base LLM" (§4 Experiments). As of 2026-06-12. original [Source](https://arxiv.org/html/2606.13662v2). ^f1
- MLE-Bench evaluation selects seven competitions from 22 Lite tasks. "curated subset of seven competitions" (§4.3). As of 2026-06-12. original [Source](https://arxiv.org/html/2606.13662v2). ^f2

## Views

- Xin and colleagues argue environment engineering is increasingly important for metric-driven research. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2606.13662v2). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

EurekAgent organizes bounded research around resources, protected evaluation, persistent artifacts, budgets and supervision interfaces. The authors emphasize environments that permit exploration while restricting evaluator access and other opportunities for score manipulation. Experiments use one named backbone model through a coding-agent interface and target mathematics, kernel optimization and machine-learning competitions with executable scores. The selected competition subset is substantially narrower than the entire Lite benchmark. Strong scores on these tasks are evidence about bounded metric optimization, with model and comparator differences limiting causal attribution to environment design alone. The current reading establishes these setup boundaries without rerunning solutions, evaluating security guarantees or checking every reported performance number.

The supplied draft additionally reports numerical optimization improvements, kernel timings and medals on the selected machine-learning tasks. It cautions that the mathematics result depends on evaluator tolerances and is not a proof of global optimality. Kernel timing repetitions assess selected solutions, whereas several candidates from one search do not supply independent search replications. Public baseline results use different models and comparison systems. API spending also omits complete human, setup and compute accounting. These extra results were not rerun or fully table-checked here. The draft's methodological conclusion is that executable scoring supports bounded discovery, while component ablations and matched comparisons would be needed to attribute gains specifically to environment design.

## Key numbers

- 7 of 22 Lite competitions evaluated.

## Methods and limits

- Author-designed environments; selected scored tasks; no rerun.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two draft facts checked in primary text.
- Title uses 'for', not 'For'; v2 affiliations list Tsinghua/Renmin, not Zhipu affiliation.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.
