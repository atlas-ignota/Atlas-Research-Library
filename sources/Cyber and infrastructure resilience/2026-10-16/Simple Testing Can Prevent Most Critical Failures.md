---
type: "source"
kind: "paper"
title: "Simple Testing Can Prevent Most Critical Failures: An Analysis of Production Failures in Distributed Data-Intensive Systems"
author: ["Yuan, Ding","Luo, Yu","Zhuang, Xin","Rodrigues, Guilherme Renna","Zhao, Xu","Zhang, Yongle","Jain, Pranay U.","Stumm, Michael"]
issued: "2014"
publisher: "USENIX Association, OSDI 14, pp. 249–265"
link: "https://www.usenix.org/conference/osdi14/technical-sessions/presentation/yuan"
accessed: "2026-10-16"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-yuan.pdf"
---

# Simple Testing Can Prevent Most Critical Failures: An Analysis of Production Failures in Distributed Data-Intensive Systems

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-yuan.pdf). Scope: Byline, §4 catastrophic failures and §5.3 developer follow-up.

## Who is behind it

University of Toronto researchers conduct retrospective bug analysis and evaluate their own checker (byline).

## Facts

- Among48 catastrophic cases,92% involved mishandled errors and "58%" were judged trivial or statement-coverage detectable (§4; §7). These are retrospective judgments, not measured outage reductions. Original study,2014. ^f1
- Of171 submitted bugs/bad practices,73 were fixed and 70 confirmed but "not fixed yet"; 17 were rejected and 11 unanswered (§5.3,p. 260). Original author/developer follow-up,2014. ^f2

## Views

- The authors advocate error-handling tests. Their sampling and counterfactual preventability estimates do not independently measure operational resilience (§§2,4). ^v1

## Reading limits

Selected passages; no independent replication.
