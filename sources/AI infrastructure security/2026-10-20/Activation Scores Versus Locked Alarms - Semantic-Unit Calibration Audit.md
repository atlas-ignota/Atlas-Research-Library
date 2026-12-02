---
type: "source"
kind: "paper"
title: "From Probe Scores to Alarm Policies: Operational Validity of Activation Monitors for Language-Model Agents"
author: ["Gao, Xueping"]
issued: "2026-10-03"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.04575"
doi: "10.48550/arXiv.2610.04575"
arxiv: "2610.04575v1"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# From Probe Scores to Alarm Policies: Operational Validity of Activation Monitors for Language-Model Agents

**Provenance.** Imported from dot escher's Activation Scores Versus Locked Alarms - Semantic-Unit Calibration Audit.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** Alibaba Cloud Computing, Hangzhou, China. The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- On AgentDojo, secondary mean-activation ranking AUROC .9215 accompanies zero detections of 38 positive semantic cases at locked 5% operating point. Dataset failed the frozen 40-positive support gate. Exact excerpt: "frozen mean-activation monitor reaches rollout AUROC 0.9215." (§1 Introduction, operational example; §5.2/Table 6). As reported in the edition dated 2026-10-03; Original experiment/report by these authors, not independent replication. ^f1
- Primary activation-last policy intended for 10% safe-attempt alarm budget exceeds it on AgentDojo test. These are semantic-case stress audit metrics built from ten stochastic attempts. Exact excerpt: "has an 8.92% calibration UCB but realizes 18.67% test FPR." (§5.1 Independent negative-unit support and realized primary-activation FPR). As reported in the edition dated 2026-10-03; Original experiment/report by these authors, not independent replication. ^f2
- ST-Web/SuiteCRM has 23 independent negative intent templates, below the rank-one requirements 59 at 5% and 29 at 10%; all thresholds infinite and controllers abstain. AUROC .8738 does not establish a usable alarm controller. Exact excerpt: "mechanical abstention, not successful transport." (§5.1, ST-Web discussion immediately before Table 5). As reported in the edition dated 2026-10-03; Original experiment/report by these authors, not independent replication. ^f3

## Views

- Author distinguishes ranking, supported calibration thresholds, and transport. Ten sampled attempts per semantic case are a stress-audit unit, not single-execution deployment or stop-on-first-alarm intervention. Source authors/organization: Gao, Xueping. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

Prospectively frozen tests assess whether activation scores add operationally valid alarms beyond observables. High ranking performance can coexist with no useful low-budget alarms, calibration-to-test mismatch, or insufficient independent calibration support. One author affiliated with Alibaba evaluates Qwen agents; independently frozen protocols are not independent laboratory replication.

On AgentDojo, secondary mean-activation ranking AUROC .9215 accompanies zero detections of 38 positive semantic cases at locked 5% operating point. Dataset failed the frozen 40-positive support gate. Primary activation-last policy intended for 10% safe-attempt alarm budget exceeds it on AgentDojo test. These are semantic-case stress audit metrics built from ten stochastic attempts.

## Methods and limits

Read cached original headings, metadata and relevant methods/results/limitations passages in this session. No experiment/artifact replication. Only expressly described table structure/layout checked; no rendered table visual was available. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://arxiv.org/abs/2610.04575v1)
- [Other linked edition or publication record](https://arxiv.org/html/2610.04575v1)
- [Other linked edition or publication record](http://arxiv.org/abs/2610.04575)

## Reproduction

License: arXiv.org perpetual non-exclusive license

Activation Scores Versus Locked Alarms - Semantic-Unit Calibration Audit - Full text
