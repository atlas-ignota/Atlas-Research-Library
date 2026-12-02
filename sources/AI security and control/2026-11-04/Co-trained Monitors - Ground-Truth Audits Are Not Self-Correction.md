---
type: "source"
kind: "paper"
title: "Improving scalable oversight with co-trained monitors"
author: ["Rudoler, Joseph H.","Tan, Kevin","Tessler, Benedict","Kong, Timothy","Adserà, Enric Boix"]
issued: "2026-09-28"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.36049"
doi: "10.48550/arXiv.2609.36049"
arxiv: "2609.36049"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Improving scalable oversight with co-trained monitors

**Provenance.** Imported from dot escher 2026-11-04/Co-trained Monitors - Ground-Truth Audits Are Not Self-Correction.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2609.36049v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "worker rewards are based on ground-truth evaluations performed on every batch." (§4). Sparse querying concerns monitor training; worker rewards still use evaluator judgments on every batch. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "this guarantee remains experimentally unvalidated." (§3.1). Section 5 repeats that compute-amplified co-training remains experimentally unvalidated. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The paper does not establish autonomous discovery of truth or production containment. ^v1

## Summary

This work connects trained oversight with adversarial online learning under occasional reliable labels. Experiments compare fixed, every-update and sparse monitors in three attack settings; co-training reduces late exploitation but sparse updating permits residual evasion. Worker rewards still rely on ground-truth evaluation every batch, so sparse monitor training is not sparse total supervision. A separate majority-vote self-training proposal aims to sharpen existing judgments, subject to action coverage and fitting assumptions, but remains experimentally unvalidated. The paper does not establish autonomous discovery of truth or production containment.

## Methods and limits

Reliable-label/online-learnability and coverage assumptions; no replication.
