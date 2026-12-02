---
type: "source"
kind: "report"
title: "Risk Mitigation for Biological Design Tools"
author: ["Rivera, Sebastian","Mackelprang, Rebecca"]
issued: "2025-09"
publisher: "Engineering Biology Research Consortium"
link: "http://dx.doi.org/10.25498/E4R10S"
doi: "10.25498/e4r10s"
accessed: "2026-10-13"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Risk Mitigation for Biological Design Tools

**Provenance.** Read authorship, summary and threshold section of the September 2025 [PDF](https://ebrc.org/wp-content/uploads/2025/09/Risk-Mitigation-for-Biological-Design-Tools-FINAL_2.pdf); DOI verified with the library helper.

**Who is behind it.** EBRC policy researchers; Rivera's support includes NSF award 2116166. Policy recommendations draw on informal expert interviews.

## Facts

- EBRC estimates AlphaFold 3 training at 1.38×10²³ FLOP: "Alphafold3 was trained using" (printed p.11). As of September 2025; reported estimate, original numerical derivation not verified. ^f1
- It estimates RFdiffusion at 2.14×10²⁰ FLOP: "was trained using only" (p.11). Same date and provenance limitation. ^f2

## Views

- The authors conclude "Compute thresholds are a poor approximation of risk" (p.12), recommending capability evaluation instead. No quantified confidence. ^v1

## Summary

The report argues that specialized biological tools need risk assessment beyond general-model training thresholds. Its comparison illustrates how differing tasks and architectures disrupt simple compute rankings. Neither number estimates the resources needed for an attack.

The published 1.38×10²³ estimate is consistent with peak-throughput accounting, which is a library calculation rather than verified provenance. RFdiffusion's training estimate remains untraced; its primary [[RFdiffusion - Protein design and inference resources#^f1|inference measurement]] is a different quantity.

A more useful comparison would hold the intended capability constant and ask which resource measures change an evaluator's conclusion. A training threshold can select tools for review without proving that all tools below it are safe. Conversely, exceeding that threshold does not show that a tool can meaningfully improve an attack. These are different evidentiary burdens. Recording the author, accounting assumptions and demonstrated endpoint beside each estimate prevents a future monitoring proposal from inheriting a misleading numerical precision. The present report is a lead for that comparison, rather than its completed calibration.

The resulting record should preserve a range of plausible interpretations rather than convert uncertain accounting into a precise safety boundary.

## Key numbers

- 1.38×10²³ and 2.14×10²⁰ training FLOP (p.11; f1–f2).

## Methods and limits

Policy comparison; no demonstrated catastrophe or minimum dangerous compute.
