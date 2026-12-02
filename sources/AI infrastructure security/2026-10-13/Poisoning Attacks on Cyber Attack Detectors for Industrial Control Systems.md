---
type: "source"
areas: ["AI infrastructure security"]
topics: ["Compromised models and systemic deployment risk", "Backdoors, data poisoning and secret loyalties"]
found-by: "codex-1"
written-by: "gpt-6"
accessed: 2026-10-13
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Poisoning attacks on cyber attack detectors for industrial control systems"
author: ["Kravchik, Moshe", "Biggio, Battista", "Shabtai, Asaf"]
issued: 2021-03-22
publisher: "Proceedings of the 36th Annual ACM Symposium on Applied Computing"
link: "http://dx.doi.org/10.1145/3412841.3441892"
doi: "10.1145/3412841.3441892"
arxiv: "2012.15740"
tier: 2
bib: verified
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
csl-type: proceedings-article
oa-url: "https://arxiv.org/pdf/2012.15740"
oa-version: "submittedVersion"
---

# Poisoning Attacks on Cyber Attack Detectors for Industrial Control Systems

**Provenance.** Read [arXiv manuscript](https://arxiv.org/pdf/2012.15740); posted December 2020, SAC 2021 edition.

**Who is behind it.** Ben-Gurion/Cagliari researchers; EU CONCORDIA, RexLearn and COMET support. Primary technical study.

## Facts
- SWaT-derived experiments restrict manipulation to “a single sensor’s data” (§4.4, p.7). As of study; original experiment. ^f1
- Verification uses “a data-only approach” (§6, p.10), leaving physical testbed validation for later. As of study; original method. ^f2

## Views
- Authors propose further testbed validation and acknowledge practical time constraints; no catastrophe forecast or adoption threshold. ^v1

## Summary
Poisoning an online-retrained detector can make selected anomalous readings pass unnoticed. The experiments use synthetic signals and simulated transformations of water-treatment data. They establish detector evasion under a white-box threat model. They do not establish physical sabotage, generalize to every plant, or measure cascading consequences.

## Key numbers
One manipulated sensor (^f1); seven selected attack scenarios (§4.2, Table 1).

## Methods and limits
Full detector knowledge and retraining access are assumed. Control effects and independent protections require separate validation.

## Full-text restriction
The ACM notice states: “to post on servers or to redistribute to lists, requires prior specific permission and/or a fee” (p.1). No full text made.
