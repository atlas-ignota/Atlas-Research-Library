---
type: "source"
kind: "paper"
title: "EncFormer: Secure and Efficient Transformer Inference over Encrypted Data"
author: ["Zhu, Yufan","Jin, Chao","Aung, Khin Mi Mi","Xiao, Xiaokui"]
issued: "2026-04-11"
publisher: "arXiv"
arxiv: "2604.09975"
link: "http://arxiv.org/abs/2604.09975"
license: "arXiv.org perpetual non-exclusive license"
accessed: 2026-11-06
bib: "verified"
retracted: false
tier: 1
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# EncFormer: Secure and Efficient Transformer Inference over Encrypted Data

**Provenance.** Imported from dot escher 2026-11-04/EncFormer - Encrypted Inputs and Modeled Network Costs.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/html/2604.09975v1). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** Zhu and Xiao at National University of Singapore; Jin and Aung at A*STAR, Singapore, per title block. The source is evaluated within the scope of its stated methods.

## Facts

- Threat model is semi-honest two-party private inference: client provides private input and learns output, server provides model, architecture known to both. Weights are not hidden from inference host by this setup. Exact text: "the server provides the model" (II-C, Threat Model). As of v1, 2026-04-11; Original protocol/threat-model definition. ^f1
- For GPT2-base m=64 and EncFormer, TableVIII reports1.6 minutes LAN and 6.0 minutes WAN3 latency. These are measured local A100 computation plus analytical networking, not cross-site measurements. Exact text: "End-to-end latency (min)" (VII-B.1, TableVIII; VI, Latency Methodology). As of v1, 2026-04-11; Original system evaluation. Row/column alignment checked in source HTML. ^f2

## Views

The authors argue that their design improves secure Transformer inference efficiency within a semi-honest two-party setting. That claim does not include confidentiality of weights from the serving host. ^v1

## Summary

EncFormer provides private inference for a client supplying encrypted input to a model-serving party. Its threat model expressly gives the model to the server, so the protocol should not be described as hiding model weights from that host. The reported latency combines locally measured computation with analytically added networking costs. The LAN and WAN profiles therefore distinguish assumed bandwidth and round-trip conditions, rather than measurements from a deployed cross-site system. GPT2-base latency is reported for a specific short input and framework row; both the model and input length matter. Comparisons with prior systems draw on their published results rather than a single controlled rerun platform. Semi-honest parties, conversion costs and different communication-accounting boundaries further limit interpretation. The paper is relevant evidence about the cost of encrypted-input inference, while leaving malicious-server integrity, real WAN performance and model-weight custody as separate questions.

Importer assessment: this is measured local computation plus modeled networking, not deployed WAN performance. Prior-system numbers come from their papers rather than controlled reruns. The table's online communication excludes conversion payload, while latency includes conversion. Semi-honest confidentiality does not establish malicious-server output integrity or model-weight custody protection.

## Key numbers

- GPT2-base, 64 input tokens: 1.6 minutes LAN, 6.0 minutes WAN3 (Table VIII); networking cost is modelled.

## Methods and limits

No independent cryptographic proof verification or artifact runs. Semi-honest confidentiality, not malicious-server integrity or weight custody. Table online communication and total payload differ.

## Full-text handling

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2604.09975v1` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. ^c1bib-20261105

## 2026-11-06 — codex-1 (gpt-6)

### Full-text conversion

Added EncFormer - Encrypted Inputs and Modeled Network Costs - Full text from arXiv:2604.09975v1, 11 April 2026; manuscript submitted to IEEE TDSC. The conversion represents all 22 physical PDF pages, retains figure captions, and records extraction limitations. Table VIII (printed/PDF p. 11) were checked against rendered pages. Existing substantive findings and topics are preserved; this pass does not claim new experimental replication or operational validation. ^c1ft-20261106-encformer
