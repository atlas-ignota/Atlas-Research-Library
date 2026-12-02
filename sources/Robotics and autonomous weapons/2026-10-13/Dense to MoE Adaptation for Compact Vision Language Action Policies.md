---
type: source
kind: paper
title: "Dense to MoE Adaptation for Compact Vision Language Action Policies"
author: ["Niu, Muchun","Chen, Shuang","Wu, Yuzhou","Tu, Xiaobing","Wang, Yinggui","Ren, Jinkui","Zhang, Xiantao","Zhang, Linfeng"]
issued: 2026-09-15
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.16503"
arxiv: "2609.16503"
accessed: 2026-10-13
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot evaluation inputs, supervision and resource accounting"]
found-by: "codex-1 (imported from dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Dense to MoE Adaptation for Compact Vision Language Action Policies

**Provenance.** Imported from dot; a parallel Codex reader checked two quotations and results/limitations/physical-evaluation context in [arXiv v2](https://arxiv.org/html/2609.16503v2), revised September 18, 2026. I reviewed that extraction and draft. Bib verified metadata; added four authors omitted by the draft. Issued records the September 15 original submission.

**Who is behind it.** Shanghai Jiao Tong University, Tianji KernalMind and Alibaba Group researchers evaluate their own method. Funding was not established. The unreplicated preprint provides compression/performance measurements, with limited evidence about deployment reliability.

## Facts

- RobotWin evaluates "all 50 DemoClean tasks"; 40% LLM deactivation achieves 42.0% success versus dense 46.7% (§IV, Table I). As of the September 2026 revision; original experiment. ^f1
- The method "does not yet reduce end-to-end inference latency": 50% deactivation takes 236 ms versus dense 212 ms at batch one (§VII). As of v2; original latency measurement, despite reduced retained parameters. ^f2

## Views

- Niu and coauthors argue footprint savings can justify modest performance loss, with routing overhead explaining current latency limits. Importer assessment: the acceptable loss depends on task consequences, and aggregate success does not establish operational safety. No confidence estimate for deployment reliability is supplied. ^v1

## Summary

AdaDE adapts dense vision-language-action policies to a mixture-of-experts structure with fewer retained language-side parameters. Its experiments ask whether memory savings can preserve much of the original policy's task performance. They do not establish faster complete control loops or safer operation.

The denominator of the compression percentage is important. Forty percent deactivation applies to the language-model component, while the whole checkpoint decreases from 3.618 billion to 2.841 billion parameters. Vision and action components remain part of the deployed stack. Routing overhead can offset the smaller active model, making batch-one latency worse in the reported comparison.

Physical tests also show that resource savings and task execution are distinct outcomes. Average success remains fairly close to the dense policy, while execution takes longer and reported memory use decreases. Corrective motions can affect execution time in addition to inference overhead.

These tests use an RTX 4090 workstation for physical inference, rather than demonstrating a fully onboard constrained-hardware deployment. The physical evaluation covers seven tasks but does not report trial counts or confidence intervals there. The result is a compact-model feasibility lead. It should not be converted into an inference-speed, lost-communication or safe-stop assurance claim without measurements of those separate endpoints.

## Key numbers

- RobotWin 50 tasks; 42.0% versus 46.7% success at 40% LLM deactivation: Table I; Fact 1.
- Batch-one 236 versus 212 ms at 50% deactivation: §VII; Fact 2.
- Physical success 61.4% versus 63.2%, execution 54.3 versus 46.0 seconds, memory 7.48 versus 9.16 GB: Appendix E/Table VI.
- Whole checkpoint 3.618B to 2.841B at 40% language-side deactivation: model-size comparison.

## Methods and limits

Simulation benchmarks and seven physical tasks, with workstation inference specified in Appendix A. Trial counts/uncertainty absent from the physical table. No communication-loss or safe-stop tests and no independent implementation audit.
