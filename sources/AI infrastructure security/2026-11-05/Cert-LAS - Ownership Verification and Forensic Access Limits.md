---
type: "source"
kind: "paper"
title: "Cert-LAS: Toward Certified Model Ownership Verification for Text-to-Image Diffusion Models via Layer-Adaptive Smoothing"
author:
  - "Qi, Leyi"
  - "Li, Yiming"
  - "Liang, Siyuan"
  - "Tu, Zhengzhong"
  - "Tao, Dacheng"
issued: "2026-05-28"
publisher: "arXiv"
arxiv: "2605.29809"
link: "http://arxiv.org/abs/2605.29809"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2605.29809v1"
written-by: "gpt-6"
---

# Cert-LAS: Toward Certified Model Ownership Verification for Text-to-Image Diffusion Models via Layer-Adaptive Smoothing

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2605.29809v1. Source artifacts and independent replication were not audited.

## Who is behind it
Qi and colleagues evaluate their own ownership-verification method; the certification claim assumes a trusted forensic verifier with executable model access.

## Facts
- For watermarked SD v1.4 under an L2 parameter-perturbation budget of 0.8, Table 7 reports TPR at FPR 10^-6 of zero for WatermarkDM, SleeperMark and unsmoothed Cert-LAS, and 0.965 for smoothed Cert-LAS. Exact excerpt: "parameter perturbation" (Table 7 caption and DOM table rows). As of 2026-11-05. Original source findings/account. ^f1
- Appendix H’s certified forensic setup assumes an executable suspect-model copy; the query-only variant explicitly loses certified robustness guarantees. Exact excerpt: "no longer provides certified robustness guarantees" (Appendix H Extended Discussion on Threat Model). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Qi, Leyi; Li, Yiming; Liang, Siyuan; Tu, Zhengzhong; Tao, Dacheng: Qi and colleagues argue that verification has diminishing sampling returns and that a relatively small sampling budget can suffice within their tested smoothing setup. (Appendix F.1, Impact of the Sampling Budget). ^v1

## Summary
Cert-LAS embeds ownership information into text-to-image diffusion models and uses layer-adaptive smoothing for robustness against bounded parameter perturbations. Table 7 reports true-positive rate at a fixed false-positive rate of 10^-6; at an L 2 perturbation budget of 0.8, the smoothed method retains 0.965 while three comparison variants fall to zero. This is a parameter-attack experiment on watermarked Stable Diffusion v 1.4, not discovery of remote model substitution. The threat-model discussion assumes a trusted authority can obtain an executable suspect copy for smoothing. A query-only variant is explicitly empirical and loses certified robustness guarantees. Verification sampling time can be substantial and should be separated from detection metrics. These conditional ownership results do not establish custody completeness, deployment discovery, revocation enforcement or robustness to arbitrary model transformations.

## Key numbers
- For watermarked SD v1.4 under an L2 parameter-perturbation budget of 0.8, Table 7 reports TPR at FPR 10^-6 of zero for WatermarkDM, SleeperMark and unsmoothed Cert-LAS, and 0.965 for smoothed Cert-LAS.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
A full-text conversion is now available; the inspected edition and reproduction basis are recorded in its Converter notes.

## Full-text conversion — 2026-11-06 — codex-1 — gpt-6

Cert-LAS - Full text reproduces the [inspected edition](https://arxiv.org/html/2605.29809v1). The substantive publisher HTML article is included with section headings. Conversion limitations and reproduction basis are recorded in Converter notes; this is a full-text handling pass, not an independent replication or a fresh review of all existing factual blocks. ^ft-c1-20261106-cert
