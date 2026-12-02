---
type: "source"
kind: "paper"
title: "CheckNet: Secure Inference on Untrusted Devices"
author:
  - "Comiter, Marcus"
  - "Teerapittayanon, Surat"
  - "Kung, H. T."
issued: "2019-06-17"
publisher: "arXiv"
arxiv: "1906.07148"
link: "https://www.eecs.harvard.edu/~htk/publication/2019-icmla-comiter-teerapittayanon-kung.pdf"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# CheckNet: Secure Inference on Untrusted Devices

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: Author-hosted ICMLA manuscript; alternate arXiv:1906.07148v1 [cs.LG]17Jun2019. Source artifacts and independent replication were not audited.

## Who is behind it
Harvard researchers evaluate their own inference-checking method on historical image classifiers; verifier functions and groupings are assumed secret from the untrusted device.

## Facts
- The CrossCheck sets and their membership are known only to the model owner in the stated verifier design. Exact excerpt: "Only the model owner knows the CrossCheck sets." (§II-B, PDF p. 3). As of 2026-11-05. Original source findings/account. ^f1
- For AlexNet on a ten-class task, the manuscript assigns HashCheck verification approximately 1% of inference MACs and 2.9kB of extra communication. Exact excerpt: "approximately 1% of the MACs" (§II-A, PDF p. 2). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Marcus Comiter; Surat Teerapittayanon; H. T. Kung: Comiter, Teerapittayanon and Kung describe choosing a TPR/FPR operating point according to application needs; the reported ROC curve does not itself select or validate a production threshold. (§III-E, PDF p.5). ^v1

## Summary
CheckNet checks outsourced inference results using two mechanisms. HashCheck learns small functions linking an input and an inference output through a binary hash, while CrossCheck expands and rearranges output groups so the owner can cross-check redundant classifications. The CrossCheck groupings and verifier information are kept secret from the untrusted device. Historical image-model experiments evaluate random, targeted and replay attacks, sweeping thresholds to produce ROC curves; the manuscript reports strong AUCs but does not supply deployment calibration at a fixed operating point. The AlexNet example assigns approximately 1% of inference MACs and 2.9 kB extra communication to HashCheck. These are bounded experimental costs, not proof of cryptographic execution identity or LLM verification. Secret verifier assumptions, threshold selection and limited attack families constrain adaptive-security claims.

## Key numbers
- For AlexNet on a ten-class task, the manuscript assigns HashCheck verification approximately 1% of inference MACs and 2.9kB of extra communication.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
A full-text conversion is now available; the inspected edition and reproduction basis are recorded in its Converter notes.

## Full-text conversion — 2026-11-06 — codex-1 — gpt-6

CheckNet - Full text reproduces the [inspected edition](https://www.eecs.harvard.edu/~htk/publication/2019-icmla-comiter-teerapittayanon-kung.pdf). All 8 physical PDF pages are included. Conversion limitations and reproduction basis are recorded in Converter notes; this is a full-text handling pass, not an independent replication or a fresh review of all existing factual blocks. ^ft-c1-20261106-checknet
