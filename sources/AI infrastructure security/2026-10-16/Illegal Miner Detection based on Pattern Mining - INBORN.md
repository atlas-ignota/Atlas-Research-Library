---
type: "source"
kind: "paper"
title: "Illegal Miner Detection based on Pattern Mining: A Practical Approach"
author: ["Amiri, Maryam","Askari, Hesam"]
issued: "2022-07"
publisher: "Journal of Computing and Security"
doi: "10.22108/jcs.2022.133306.1096"
link: "https://doi.org/10.22108/jcs.2022.133306.1096"
license: "https://creativecommons.org/licenses/by-nc/4.0/"
tier: 1
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Undeclared compute discovery and mining enforcement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Illegal Miner Detection based on Pattern Mining: A Practical Approach

**Provenance.** Full publisher PDF read through web; helper and screenshot requests timed out. DOI verified by bib. PDF says online 1 October 2022; helper supplies July issue date. [Publisher](https://jcomsec.ui.ac.ir/article_26946.html).

**Who is behind it.** Arak University researcher and Markazi utility employee evaluating their own method.

## Facts

- "58 customers", 41 miners/17 others, with 20 days of 15-minute readings; LOOCV trains 57, tests one (§§4–5.2, pp.4,7). Original study, 2022. ^f1
- Extracted Table 8 reads TN12/FP5/FN0/TP41 (§5.2,p.7): provisional derived accuracy 53/58=91.4%, recall 100%, FPR 29.4%. "trained INBORN based on 57". Original counts; screenshot alignment could not be confirmed. ^f2
- Ten inspected high-scoring incumbent candidates: "none of them had any miners". INBORN reduced 114 candidates to 13 without reported inspection-confirmed yield (§5.4,p.9). Original operational example. ^f3

## Views

- Authors favor interpretable patterns for practical detection; f3 supports candidate triage, not validated discovery success. ^v1

## Summary

Frequent-pattern rules and a tree improve this selected utility sample. Precision is approximately 89% in p.8 prose. Common industrial loads mimic miners.

## Key numbers

Sample, provisional metrics, operational checks: f1–f3.

## Methods and limits

Rule selection within folds is unestablished. Printed recall formula is erroneous; f2 uses standard TP/(TP+FN). Same utility/counts as [[Illegal Miner Detection using DMD - Simorgh 2025]] suggest overlap. No population recall, MW, operating duration or demonstrated theft-bypass coverage.
