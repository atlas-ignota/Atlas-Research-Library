---
type: "source"
kind: "paper"
title: "Quantization-Tolerant Gradient Auditing for Active Inference-Attack Detection in Federated Learning"
author: ["Kuehne-Schlinkert, Michael"]
issued: "2026-10-09"
publisher: "arXiv"
arxiv: "2610.13311"
link: "http://arxiv.org/abs/2610.13311"
license: "arXiv perpetual non-exclusive license"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# Quantization-Tolerant Gradient Auditing for Active Inference-Attack Detection in Federated Learning

**Provenance.** Imported from dot escher 2026-11-04/Gradient Auditing - Clean-Copy Evasion and State Binding.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/html/2610.13311v1). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** Michael Kuehne-Schlinkert at Katulu GmbH evaluates his own method. Funding is attributed to Germany’s BMWK under a Bundestag decision. The paper discloses generative-AI assistance with experiments/editorial work and retains author responsibility.

## Facts

- The CIFAR-10 setup uses five clients, twelve rounds, eight seeds and a 2.2M-parameter CNN (Table I caption). The checksum axis detects "48/48 attacker-instances" with no block mismatches across 320 "honest client-instances" (§VI-A). Original v1 experiment, October 9, 2026; this zero-mismatch result does not apply to every timing configuration. ^f1
- For an attacker answering audits on a clean copy, §VI-E reports detection 0/48 and says "it is never caught on either axis". The same paragraph refers to "all 72" instances; that denominator discrepancy remains unresolved. Original implemented evasion result in the October 2026 v1, not merely a hypothetical attack. ^f2

## Views

The author identifies binding audited state to actual computation as remaining work. Trusted-execution and proof-based remedies are proposals, not demonstrated fixes. ^v1

## Summary

The method audits federated clients for consistency between expected and returned gradients under quantization. In a small controlled setup, checksum-based detection identifies the tested active state manipulations without block mismatches among honest instances. That result is narrower than universal attack detection or a claim that all timing-based configurations have no false positives. An implemented clean-copy evasion defeats the central check by answering audits on untouched state while conducting the attack using a replica. The source therefore directly separates consistency of audited state from binding of that state to the computation an adversary actually performs. Trusted execution or proofs are discussed as future binding measures rather than implemented fixes. Timing baselines have additional blind spots and noisy false positives. The source is useful negative evidence about an apparent audit success under an adaptive state-selection strategy. It is not a serving-attestation system, an inference-confidentiality protocol or proof of deployed remediation.

Importer assessment: detecting mutation of audited state does not bind the audited computation to the attacked computation. Clean-copy evasion defeats the central measurement without breaking the checksum. Proposed trusted-execution or cryptographic binding is not an implemented fix. This is federated-client auditing, not serving attestation, inference confidentiality or proof of deployed remediation; timing observations should not be generalized to arbitrary networks.

## Key numbers

- Five clients, twelve rounds, eight seeds; checksum detection 48/48 and zero mismatches over 320 honest instances (§VI-A); clean-copy 0/48 with conflicting reference to 72 (§VI-E).

## Methods and limits

Read title/byline/funding, threat model, hardware assumptions, setup, §§VI-A/B/E, limitations and AI-use disclosure. Did not run the GitHub artifact.

## Full-text handling

Gradient Auditing - Clean-Copy Evasion and State Binding - Full text. The dated update below identifies the converted edition and its limits.

The original was available for the targeted checks. A separate library full-text conversion remains wanted.

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2610.13311v1` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. ^c1bib-20261105

### Full-text provenance

Converted the cached arXiv HTML article supplied in the brief; no source was downloaded again. The complete article body, references and appendices are represented; navigation and the site footer are omitted. The conversion records its source, reuse basis, method and limitations in Converter notes. This pass checked document identity and conversion coverage; it did not re-evaluate the source note’s substantive claims. ^c1ft-20261105
