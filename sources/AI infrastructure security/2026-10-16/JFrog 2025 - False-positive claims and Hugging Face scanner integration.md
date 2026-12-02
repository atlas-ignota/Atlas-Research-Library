---
type: "source"
kind: "post"
title: "JFrog and Hugging Face Join Forces to Expose Malicious ML Models"
author: ["Cohen, David"]
issued: "2025-03-04"
publisher: "JFrog"
link: "https://jfrog.com/blog/jfrog-and-hugging-face-join-forces/"
bib: "page"
tier: 2
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# JFrog and Hugging Face Join Forces to Expose Malicious ML Models

## Provenance
Original JFrog integration/research post, found by following the 2024 scan account. Read the classification-method discussion, statistics and three examples in the helper page. The community crosspost is the same work: https://jfrog.com/community/ai/jfrog-and-hugging-face-join-forces-to-expose-malicious-ml-models/.

## Who is behind it
JFrog Senior Security Researcher David Cohen describes a service his employer sells and integrates into Hugging Face. Marketing language about accuracy goes beyond the disclosed validation detail. The firm's intent-sensitive definition differs from scanners deliberately flagging any arbitrary execution.

## Facts
- JFrog claims analysis of “all Hugging Face models flagged” unsafe due to Pickle scanning found “more than 96% of them are false positives” (What if the issue is much bigger than you think). Original vendor reclassification as of March 4, 2025. The post gives no raw unsafe count, frozen snapshot, released labels or independent review protocol. ^f1
- It separately says “28k+ models in Hugging Face are marked as suspicious” (same section). Original claimed label count, March 2025; suspicious is not the same cohort as Pickle unsafe, and these are not 28,000 confirmed malicious artifacts. ^f2
- An illustrative supposedly malicious Keras layer executes “calc.exe” (Case Study 3). Original example, March 2025; this demonstrates arbitrary execution, not a harmful payload or victim compromise. Treating a suspicious label as a false negative depends on the vendor's desired labeling semantics. ^f3

## Views
- Cohen argues decompilation, evidence normalization and contextual analysis reduce alert noise compared with import lists (JFrog Evidence-Engine Methodology). Examples support a mechanism, but the post supplies no reproducible sensitivity/specificity benchmark for the claimed improvement. ^v1

## Summary
This source explains why counts of platform warnings and counts of payloads differ so much. The vendor calls ordinary dynamic attribute retrieval benign where simpler rules flag it. It also shows transitive loading and Keras bytecode as cases where inspection beyond a single import is useful. These examples illuminate mechanisms and classification disagreements.

The quantitative claim is a reclassification of already unsafe-labeled models, not an all-model false-positive rate. Without the raw population and independently reviewed ground truth, its greater-than-96% figure cannot establish scanner accuracy. The 28k suspicious count concerns a different label and potentially different formats. A calculator proof of concept is deliberately executable, but whether its label is a false negative depends on whether the target is code execution, harmful intent or a categorical warning. The post is also a product-integration announcement, and its concluding language restates the 96% finding as a reduction in false positives; those formulations should not be treated as two independent controlled results. It provides no malicious prevalence denominator or scan-latency measurement.

## Key numbers
- >96% vendor-reclassified false positives among unsafe Pickle labels; raw N not given (f1).
- 28k+ suspicious models, separate cohort (f2).

## Methods and limits
Vendor explains an extraction/context pipeline and selected examples but omits a full labeling protocol, confidence intervals and released evaluation corpus. Differences from execution-risk classifiers may be definitional rather than errors.
