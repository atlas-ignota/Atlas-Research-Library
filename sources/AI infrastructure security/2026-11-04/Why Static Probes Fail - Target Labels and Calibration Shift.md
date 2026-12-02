---
type: "source"
kind: "paper"
title: "Why Static Probes Fail: Context Determines Deception Feature Composition"
author: ["Huang, Yao","Chen, Siyuan","Zhou, Zhenghan","Dong, Yinpeng"]
issued: "2026-10-20"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.27577"
doi: "10.48550/arXiv.2610.27577"
arxiv: "2610.27577"
accessed: "2026-11-04"
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Activation probes for deception and misuse"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Why Static Probes Fail: Context Determines Deception Feature Composition

**Provenance.** Imported from dot escher 2026-11-04/Why Static Probes Fail - Target Labels and Calibration Shift.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.27577v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "approximately 10 labeled examples for each new domain" (§4.2). The gate adapts on a roughly ten-example support set and reserves remaining examples for evaluation. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "use 10k samples from the Alpaca dataset" (§5.1ControlDomainCalibration). The 5% threshold uses Alpaca controls; target-domain honest false positives are separately measured, not guaranteed at 5%. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The inspected passages do not establish adversarial robustness, uncertainty-calibrated deployment performance or full detection coverage. ^v1

## Summary

DDSN combines activation directions through a learned domain-adaptive gate. It adapts using about 10 labeled examples from a new domain, so the evaluated transfer is not label-free. Thresholds are calibrated on 10,000 Alpaca control examples; false positives on target-domain honest examples are a separately measured quantity at that same threshold. This distinction matters because strong ranking quality and calibrated control-set error do not guarantee high operational recall or low target-domain false alarms. The study uses two models and selected deception benchmarks. The inspected passages do not establish adversarial robustness, uncertainty-calibrated deployment performance or full detection coverage.

## Methods and limits

Selected original passages checked; no artifact audit, deployment validation or replication.
