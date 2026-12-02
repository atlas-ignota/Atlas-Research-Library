---
type: "source"
kind: "paper"
title: "Merged, Not Measured: An Empirical Study of Performance Issues Fixed by Coding Agents"
author: ["Qi, Zhenyu", "Li, Haotang", "Chen, Jinfu", "Chen, Huashan", "Zhao, Yutong", "Zhu, Derui", "Cerny, Tomas", "Liu, Bo", "He, Sen"]
issued: "2026-09-29"
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.37985"
arxiv: "2609.37985v1"
doi: "10.48550/arXiv.2609.37985"
accessed: "2026-10-20"
license: "arXiv perpetual non-exclusive license"
tier: 1
areas: ["AI capabilities and trajectory", "AI security and control"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Merged, Not Measured: An Empirical Study of Performance Issues Fixed by Coding Agents

**Provenance.** Imported from dot escher's `Merged Performance Fixes - Acceptance Is Not Measured Delivery.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** Qi and colleagues evaluate selected coding-agent fixes; they acknowledge possible same-vendor judging and re-execution bias.

## Facts

- The merged-fix sample contains 30 purposively selected changes eligible for deterministic in-process measurement and feasible builds. "sample is purposive" (Section 3.5.1). As of 2026-09-29; Original study or audit by the named authors/organization. ^f1

- At the primary workload, 18 fixes met the delivery criterion, three improved below their claims and nine showed no significant gain or regressed. "Eighteen of the 30 merged fixes meet our delivery criterion" (Sections3.5.2 and7.3). As of 2026-09-29; Original study or audit by the named authors/organization. ^f2

## Views

- The authors argue that merge acceptance and passing submitted tests do not necessarily demonstrate the claimed performance improvement. Confidence is not quantified in the checked passages. ^v1

## Summary

The study remeasures selected performance fixes before and after merging. Its delivery criterion combines magnitude, statistical evidence and claim matching. Small purposive samples and different rejected/merged protocols prevent a population failure rate or a causal conclusion about maintainers identifying good agent work.

## Methods and limits

Two narrative result groups checked; no benchmark replication. Preserve workload, eligibility and delivery criteria when using the counts.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2609.37985v1)
- [Canonical bibliographic record](https://arxiv.org/abs/2609.37985)

## Reproduction

Merged Performance Fixes - Acceptance Is Not Measured Delivery - Full text preserves the inspected edition. See the dated full-text pass below for conversion scope and limits.
