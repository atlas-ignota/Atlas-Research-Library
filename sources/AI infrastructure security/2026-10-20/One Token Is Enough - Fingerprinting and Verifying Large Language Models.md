---
type: "source"
kind: "paper"
title: "One Token Is Enough: Fingerprinting and Verifying Large Language Models from Single-Token Output Distributions"
author: ["Bruckner, Tomáš"]
issued: "2026-07-11"
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.10252"
arxiv: "2607.10252"
original: "https://arxiv.org/html/2607.10252v1"
version: "Read v1 dated 2026-07-11; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# One Token Is Enough: Fingerprinting and Verifying Large Language Models from Single-Token Output Distributions

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/One Token Is Enough - Fingerprinting and Verifying Large Language Models.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2607.10252v1); this is a source reading, without experimental replication.

## Who is behind it

Bruckner, Prague University of Economics and Business, evaluates his own method, not independent endpoint certification. Read complete original HTML prose and tables; figures, artifacts and preregistration unverified. No replication or PDF saved.

## Facts

- The selected OpenRouter census spans 165 model identifiers and 53 serving providers; it is not independently established weight identity. Exact excerpt: "165 models across 19 family labels" (§V, Models). As of catalog snapshot 2026-07-06, reported 2026-07-11. original dataset construction ^f1
- Genuine verification trials are split halves of collected samples, rather than independent future deployment audits. Exact excerpt: "split by repetition parity, hence time-interleaved" (§IV-D, Verification). As of 2026-07-11. original verification protocol ^f2

- The full 40-cell fingerprint battery achieves a reported 7.3% equal-error rate in split-half verification. The genuine comparisons use time-interleaved halves of collected samples and swept thresholds; this is not a prospective independent deployment audit. Exact excerpt: "7.3% equal error rate" (Abstract; verification protocol and split-sample analysis in §IV-D and §VI-C). As of 2026-07-11. Original author evaluation; not independently replicated here. ^f3

## Views

- Bruckner argues one-token distributions offer inexpensive fingerprints; adaptive prompt resistance and long-term reference stability remain limitations. ^v1

## Summary

Using ten short tasks in four languages, the paper fingerprints 165 selected OpenRouter model identifiers across 53 serving providers. Sampling uses 30 repetitions at temperature 1, reduced to 15 for expensive models (§V). Split-half verification reports 7.3% equal-error rate over 165 genuine and 27,060 impostor comparisons (§VI-C); genuine halves are time-interleaved samples and thresholds are swept. Cross-provider verification AUC is 0.880 versus 0.971 within the same provider mix (§VI-A). These behavioral fingerprints can flag anomalies, but labels are provider claims rather than independent weight identities. Serving differences and shared ancestry complicate attribution. The author explicitly leaves a dedicated paraphrase-invariance experiment to future work (§VII-B).

## Methods and limits

Abstract, §IV-D, §V, §VI-A/C and §VII-B/D excerpts; no artifacts/replication or image digitization.

No same-family-only error rate established; threshold-swept split-half study; mutable serving environments; mandatory-reasoning endpoints excluded; adaptive-provider resistance argued rather than tested.

## Import checks and corrections

- No material factual correction found in checked prose; treat claimed-model anomalies as screening, not proof of substitution.

## Source and versions

- https://arxiv.org/html/2607.10252v1
