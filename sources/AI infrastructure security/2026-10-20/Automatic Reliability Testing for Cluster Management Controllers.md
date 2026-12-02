---
type: "source"
kind: "paper"
title: "Automatic Reliability Testing for Cluster Management Controllers"
author: ["Sun, Xudong","Luo, Wenqing","Gu, Jiawei Tyler","Ganesan, Aishwarya","Alagappan, Ramnatthan","Gasch, Michael","Suresh, Lalith","Xu, Tianyin"]
issued: "2022-07"
publisher: "USENIX, 16th Symposium on Operating Systems Design and Implementation"
link: "https://www.usenix.org/system/files/osdi22-sun.pdf"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Automatic Reliability Testing for Cluster Management Controllers

**Provenance.** Imported from dot escher's Automatic Reliability Testing for Cluster Management Controllers.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected original introduction/design and evaluation/limitations passages. 

**Who is behind it.** Sun and coauthors evaluate their own Sieve controller-testing tool in a USENIX systems paper; affiliations and funding not independently checked here.

## Facts

- Sieve found46 new bugs in10 Kubernetes controllers;35 confirmed and 22 fixed by report. Exact excerpt: "Sieve found 46 new bugs in total" (Introduction, contributions). As of 2022-07; Original author-run evaluation. ^f1
- Eight of 227 test failures were false alarms;219 arose from 46 bugs. Exact excerpt: "It reports a total of 227 test failures for the ten evaluated controllers." (5.3 False Positives). As of 2022-07; Original evaluation. ^f2

## Views

- Sun et al.: Automatic perturbation testing improves reliability checks but is neither sound nor complete. Reasoning: Workloads and state interfaces bound coverage; differential oracles have false positives/negatives. Confidence/limits: Explicit limitations; historical benchmark sample. ^v1

## Summary

Sieve tests cluster-management controllers by perturbing their view of intermediate, stale or unobserved state and comparing outcomes/transitions with reference executions. The authors evaluate ten Kubernetes controllers and report 46 new bugs,35 confirmed and 22 fixed. Of227 reported test failures,219 were true alarms associated with those46 bugs and eight were false positives; failures are not independent bugs. The authors explicitly describe testing as neither sound nor complete because workloads, perturbation patterns and interface-visible state limit coverage. This informs control-plane verification rather than proving global AI cessation.

## Key numbers

- Sieve found46 new bugs in10 Kubernetes controllers;35 confirmed and 22 fixed by report. (Introduction, contributions).
- Eight of 227 test failures were false alarms;219 arose from 46 bugs. (5.3 False Positives).

## Methods and limits

Illinois/VMware authors' own tool evaluation; source/artifacts and issue links not independently replicated.
