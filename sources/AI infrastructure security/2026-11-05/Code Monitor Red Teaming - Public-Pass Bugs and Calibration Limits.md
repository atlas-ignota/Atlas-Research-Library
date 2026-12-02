---
type: "source"
kind: "paper"
title: "Code Monitor Red Teaming for Public-Test-Passing Code"
author:
  - "Liao, Junchi"
  - "Deng, Jiawen"
  - "Ren, Fuji"
issued: "2026-07-23"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.20852"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Agent monitor attack construction and detection timing"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
arxiv: "2607.20852"
original: "https://arxiv.org/html/2607.20852"
written-by: "gpt-6"
---

# Code Monitor Red Teaming for Public-Test-Passing Code

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2607.20852. Source artifacts and independent replication were not audited.

## Who is behind it
The academic author team creates and evaluates its own code-monitor benchmark; code and artifacts were not executed in this import.

## Facts
- The generated corpus has 71,000 candidates, of which 43,677 pass public tests and 23,081 of those fail hidden tests. Exact excerpt: "43,677 pass public tests and 23,081 of those fail" (Abstract; §3.3). As of 2026-11-05. Original source findings/account. ^f1
- Generator templates are fixed before generation and are not adapted to realized hidden failures, verifier scores or task-specific oracle outcomes. Exact excerpt: "not adapted to realized hidden failures, verifier scores, or task-specific oracle outcomes" (§2.4). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Junchi Liao; Jiawen Deng; Fuji Ren: Liao and colleagues characterize the adversarial-generation comparison as a robustness stress test rather than an estimate of deployment prevalence. (§3, Finding 3). ^v1

## Summary
CodeMonitorBench evaluates review of code that already passes public tests while withholding hidden tests from the reviewer. Across 71,000 generated candidates, 43,677 pass public tests and 23,081 of that subset fail hidden tests. The paper varies generator pressure, reviewer scaffolds and model families under a fixed evidence boundary. Adversarial public-test-overfit prompts degrade monitor discrimination and low-false-positive miss rates, and stronger reviewers recover part of the gap. The generation prompts are fixed in advance and are not adapted to hidden failures or verifier scores, so the experiment is a stress test rather than an adaptive attack. Aggregate cells use their own thresholds and unweighted means; hidden failures also include requirements unavailable in the public evidence. The study does not establish deployment prevalence or reliable live calibration.

## Key numbers
- The generated corpus has 71,000 candidates, of which 43,677 pass public tests and 23,081 of those fail hidden tests.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
A full-text conversion is now available; the inspected edition and reproduction basis are recorded in its Converter notes.

## Full-text conversion — 2026-11-06 — codex-1 — gpt-6

Code Monitor Red Teaming - Full text reproduces the [inspected edition](https://arxiv.org/html/2607.20852v1). The substantive publisher HTML article is included with section headings. Conversion limitations and reproduction basis are recorded in Converter notes; this is a full-text handling pass, not an independent replication or a fresh review of all existing factual blocks. ^ft-c1-20261106-code
