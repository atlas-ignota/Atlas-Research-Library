---
type: "source"
kind: "paper"
title: "Characterizing and Defending Utility-Hijacking in Instruction-Tuning Data Selection"
author: ["Ren, Yahao","Lou, Jian","Zheng, Huadi","Duan, Jiawei"]
issued: "2026-10-21"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.29886"
doi: "10.48550/arXiv.2610.29886"
arxiv: "2610.29886"
accessed: "2026-11-04"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Characterizing and Defending Utility-Hijacking in Instruction-Tuning Data Selection

**Provenance.** Imported from dot escher 2026-11-04/CONCERT - Selection Certificates Do Not Certify Safety.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.29886v1).

**Who is behind it.** Sun Yat-sen University and Huawei researchers evaluating their own defense.

## Facts

- The source states "not a false-positive rate on clean data" (CONCERT-Audit). 1000 reshuffles keep contaminated pool and scores fixed; source-exchangeability family alarm 2.9–5.1%; strong suppliers may flag without malice. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "does not certify poison-free selection" (Supplementary Proofs, Proposition3 proof). Set-containment certificate does not bound poison count, enrichment or downstream harm. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The implementation and experiments were not independently reproduced. ^v1

## Summary

CONCERT combines supplier over-selection auditing with consensus between two data selectors. Its reported alarm experiment reshuffles supplier assignments within an already contaminated pool; the resulting family-level alarm probability is not a clean-data false-positive rate. Strong suppliers may also trigger review, so an alarm is not proof of malice. The mathematical selection certificate establishes set containment inside two rank prefixes, rather than a bound on poison counts or downstream harm. The paper's downstream code discussion audits existing checkpoints instead of retraining on a reduced pool. These distinctions preserve the usefulness of provenance and selection checks while limiting conclusions about admitted-data safety. The implementation and experiments were not independently reproduced.

## Methods and limits

Selected main text and supplement read; no implementation/experiments replicated. Main code-scope prose confirms checkpoint audit rather than retraining.
