---
type: "source"
kind: "paper"
title: "Scaling up FHE-based Privacy-Preserving ML: Higher Throughput, Longer Inputs for LLama-3-8B"
author: ["Park, Jaiyoung","Park, Sejin","Park, Jai Hyun","Ahn, Jung Ho","Cheon, Jung Hee","Hanrot, Guillaume","Kim, Jung Woo","Park, Minje","Stehlé, Damien"]
issued: "2026-01-26"
publisher: "arXiv"
arxiv: "2601.18511"
link: "http://arxiv.org/abs/2601.18511"
license: "CC BY-NC-ND 4.0"
accessed: "2026-11-05"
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

# Scaling up FHE-based Privacy-Preserving ML: Higher Throughput, Longer Inputs for LLama-3-8B

**Provenance.** Imported from dot escher 2026-11-04/Sylph - Private Token Scope and Llama Inference Costs.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/html/2601.18511v2). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** The preprint includes Seoul National University and CryptoLab authors. CryptoLab supplies the HEaaN2 library used in the experiments, creating a direct product interest. Proofs and artifacts were not independently validated.

## Facts

- On eight RTX PRO 6000 GPUs, the abstract reports 128 encrypted input tokens taking "20s for summarization and 18s (per output token) for generation" (Abstract; Contributions identifies the first as prefill). Original v2 experiment, June 17, 2026; no WAN deployment measurement is established. ^f1
- For 4,096 total input tokens, "the last 128 being encrypted", the source reports 64 seconds prefill and 22 seconds per generated token on the same eight-GPU setup (Abstract; Contributions). Original v2 experiment; the remaining 3,968 input tokens are public. ^f2

## Views

The authors claim higher throughput and longer-input support for privacy-preserving inference. That claim is conditional on the reported hardware and private-token scope. ^v1

## Summary

The Sylph work reports FHE-based Llama inference with explicit model, hardware and private-input scope. Its shorter-input example encrypts all 128 input tokens, while the long-context example encrypts only the final 128 of 4,096. The latter therefore demonstrates a long public prefix with a smaller private suffix, rather than privacy for the entire context. Prefill and per-output-token times are separate costs and should remain separate. The model’s weights are laid out as plaintext polynomial data for computation, so encrypted client input does not imply hiding those weights from the serving host. Comparisons with previous systems involve different hardware and some estimated timings, rather than a matched deployment benchmark. This makes the paper useful for assessing the cost and scope of private-input inference, with the hardware denominator and encrypted-token denominator retained. Malicious-output integrity, WAN performance and protection of model weights from their host are not demonstrated.

Importer assessment: long-context performance does not mean all 4,096 tokens are private. Input confidentiality is not model-weight hiding from the inference host or demonstrated malicious-output integrity. Cross-system speed comparisons use different hardware; no matched deployment or WAN benchmark is established.

## Key numbers

- 128 encrypted inputs: 20-s prefill, 18 s/output token; 4,096 inputs with only last 128 encrypted: 64 s and 22 s/output token; eight RTX PRO 6000 GPUs (Abstract).

## Methods and limits

Read v2 abstract, contributions, implementation/model conversion, experimental setup and results context; not all proofs or artifacts.

## Full-text handling

Sylph - Private Token Scope and Llama Inference Costs - Full text. The dated update below identifies the converted edition and its limits.

The original was available for the targeted checks. A separate library full-text conversion remains wanted.

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2601.18511v2` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. The helper gives the initial arXiv issue date, 2026-01-26. The linked conversion is v2, which the source note identifies as 2026-06-17; the full text retains that edition date. ^c1bib-20261105

### Full-text provenance

Converted the cached arXiv HTML article supplied in the brief; no source was downloaded again. The complete article body, references and appendices are represented; navigation and the site footer are omitted. The conversion records its source, reuse basis, method and limitations in Converter notes. This pass checked document identity and conversion coverage; it did not re-evaluate the source note’s substantive claims. ^c1ft-20261105
