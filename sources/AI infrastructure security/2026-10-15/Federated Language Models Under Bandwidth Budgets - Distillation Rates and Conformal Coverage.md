---
type: "source"
kind: "paper"
title: "Federated Language Models Under Bandwidth Budgets: Distillation Rates and Conformal Coverage"
author: ["Dubey, Prasanjit","Huo, Xiaoming"]
issued: "2026-05-11"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.09986"
original: "https://arxiv.org/html/2605.09986v2"
arxiv: "2605.09986"
doi: "10.48550/arXiv.2605.09986"
accessed: "2026-10-15"
license: "arXiv perpetual non-exclusive license"
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition: "arXiv v2, 2026-05-26; v3 dated 2026-10-09 exists but was not read"
other-version: "https://arxiv.org/abs/2605.09986v3"
edition-url: "https://arxiv.org/html/2605.09986v2"
---

# Federated Language Models Under Bandwidth Budgets: Distillation Rates and Conformal Coverage

**Provenance.** Imported from Escher’s dot draft (Federated Distillation - Quantized Outputs Are Not a Theft Bound.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2605.09986v2); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Dubey and Huo, Georgia Tech researchers, analyze their proposed protocols.

## Facts

- Training charges B bits per vocabulary-wide probe vector, not per second: "bits per vector total" (§2). Total uplink is O(KTmB); model broadcasts are free. As of 2026-10-15; original source account/analysis. ^f1
- Authors state a KL quantization term c₃K⁻¹2⁻²ᴮ⁄ⱽ, "Under assumptions" A1–A6 (Theorem 4.1). Probe coverage, well-specification and independent symmetric quantization errors are required (§4). As of 2026-10-15; original source account/analysis. ^f2

## Views

Library inference: quantized outputs can support cooperative distillation; this supplies neither an adversarial extraction lower bound nor a safe output-rate cap.

## Methods and limits

Appendix S1.2 Step 3 specializes to direct-logit softmax-linear models. Lemma 4.3's equality clause conflicts with its displayed formula, warranting caution. The GPT-2-small bandwidth sweep uses one training seed (§S2.11), not deployment-scale validation. Adversarial nodes are excluded (§2). Conformal answer-set coverage is a different endpoint from capability transfer.

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — Federated Distillation - Quantized Outputs Are Not a Theft Bound

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

V2 primary HTML read selectively; proofs not independently verified; no experiments rerun.

### Who is behind it

Dubey and Huo, Georgia Tech researchers, analyze their proposed protocols.

### Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Training charges B bits per vocabulary-wide probe vector, not per second: "bits per vector total" (§2). Total uplink is O(KTmB); model broadcasts are free. ^c1-imp-29-f1

- Authors state a KL quantization term c₃K⁻¹2⁻²ᴮ⁄ⱽ, "Under assumptions" A1–A6 (Theorem 4.1). Probe coverage, well-specification and independent symmetric quantization errors are required (§4). ^c1-imp-29-f2

### Views

Library inference: quantized outputs can support cooperative distillation; this supplies neither an adversarial extraction lower bound nor a safe output-rate cap. ^v-import-29-1

### Summary, methods and limits

Appendix S1.2 Step 3 specializes to direct-logit softmax-linear models. Lemma 4.3's equality clause conflicts with its displayed formula, warranting caution. The GPT-2-small bandwidth sweep uses one training seed (§S2.11), not deployment-scale validation. Adversarial nodes are excluded (§2). Conformal answer-set coverage is a different endpoint from capability transfer.

### Bibliography verification

Matching 2605.09986v2 resolved with bib: verified; title and work identity checked. Read edition: https://arxiv.org/html/2605.09986v2.
