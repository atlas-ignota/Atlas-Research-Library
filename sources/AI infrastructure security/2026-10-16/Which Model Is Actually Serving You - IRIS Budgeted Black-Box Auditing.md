---
type: "source"
kind: "paper"
title: "Which Model Is Actually Serving You? IRIS: Budgeted Black-Box Auditing of Model Substitution and Routing Dilution in LLM Gateways"
author: ["Zhang, Yuewei","Zhang, Zhi-Hai","Qin, Hanzhang"]
issued: 2026-07-23
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.20860"
arxiv: "2607.20860"
original: "https://arxiv.org/html/2607.20860v1"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Remote attestation of AI inference"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Which Model Is Actually Serving You? IRIS: Budgeted Black-Box Auditing of Model Substitution and Routing Dilution in LLM Gateways

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://arxiv.org/html/2607.20860v1.

## Who is behind it
Tsinghua/NUS researchers evaluate their own method; external-data reuse is not independent validation.

## Facts

- 218 margin-qualified pairs: honest FPR mean.017, max.557; exact binomial hardening max.39. Values stated in prose. Exact wording: "mean 0.017" (AppendixS3, FPRtailparagraph). As of July 2026 preprint v1; original simulated mixtures over real API responses ^f1
- Disjoint selection power.66 versus full-bank.85; matched half-bank control also.66, suggesting halved data bank rather than selection bias explains power loss. Exact wording: "held-out" (AppendixS3Marginvalidity). As of July 2026 preprint v1; original ablation ^f2

## Views

- Zhang et al. advocate budgeted black-box audits (§ 7). Useful diagnostic proposal, not deployment-identity certification. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
IRIS investigates model substitution and routing dilution using a budgeted behavioral audit. Its controlled mixtures permit evaluation against constructed conditions, while live provider comparisons test differences without authenticating the advertised serving implementation. Calibration is conditional on selected model pairs and probe choices. Large errors for some honest pairs can be hidden by an aggregate average, and overlapping selection information can exaggerate apparent power. These distinctions matter more for assurance than a single overall detection score. The imported draft also notes unresolved adaptive probe-recognition challenges. The method is a diagnostic proposal, rather than certification of model identity or proof of covert substitution by any particular provider. Authenticated execution provenance remains a separate source of evidence.

## Key numbers

- 218 margin-qualified pairs: honest FPR mean0.017, max0.557; exact-test hardening max0.39 (AppendixS3). Disjoint-selection power0.66 matches the half-bank control, versus0.85 for the full bank (same appendix).

## Methods and limits
Calibration, honest-window and audit data are separated; aggregate FPR is conditional on selected pairs. Fully adaptive semantic probe recognition remains open (S3, S12). Real-provider comparisons test distributional equality, not verified covert substitution or causes. MET corroboration uses another classifier (S15).
