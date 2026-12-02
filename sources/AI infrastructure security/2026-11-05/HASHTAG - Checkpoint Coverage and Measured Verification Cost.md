---
type: "source"
kind: "paper"
title: "HASHTAG: Hash Signatures for Online Detection of Fault-Injection Attacks on Deep Neural Networks"
author: ["Javaheripi, Mojan","Koushanfar, Farinaz"]
issued: "2021-11-02"
publisher: "arXiv"
arxiv: "2111.01932"
link: "http://arxiv.org/abs/2111.01932"
accessed: 2026-11-06
bib: "verified"
retracted: false
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# HASHTAG: Hash Signatures for Online Detection of Fault-Injection Attacks on Deep Neural Networks

**Provenance.** Imported from dot escher 2026-11-04/HASHTAG - Checkpoint Coverage and Measured Verification Cost.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/pdf/2111.01932). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** Mojan Javaheripi and Farinaz Koushanfar are UC San Diego electrical and computer engineering researchers evaluating their own method. Funding was not separately investigated.

## Facts

- For the tested 8-bit MobileNetV2, the paper reports "96.2% detection rate with 3 checkpoints" and "reaches perfect accuracy with 5" (§V-C.2, PDF p.7). Original benchmark experiment, arXiv v1 dated November 2, 2021; these are model-level attack-detection results, not exhaustive changed-weight coverage. ^f1
- The authors state "We measure HASHTAG runtime on the Jetson TX2" (§V-C.4, PDF p.8). Table III on that page gives ResNet18 GPU inference 198.5 ms and detection 0.7 ms with two checkpoint layers; listed detection times span 0.1–1.8 ms. Row and column alignment was visually checked in the rendered PDF. Original 2021 measurements, not production LLM latency. ^f2

## Views

The authors argue that compact hashes can provide inexpensive online fault-injection detection; coverage and protected-reference assumptions qualify that claim. ^v1

## Summary

HASHTAG checks selected neural-network layers using compact hash signatures. Experiments on quantized image classifiers show that adding checkpoints changes detection coverage; a perfect result at one tested configuration is not evidence that every weight change will always be detected. The work also measures runtime on a Jetson TX2, allowing the cost of a check to be distinguished from the ordinary model-inference time. Those measurements are not a distribution of detection delay in a deployed LLM service. The method assumes a protected reference and secret ordering, with secure on-chip storage in its principal threat model. The paper’s later argument that small secrets are difficult to target should not be treated as verification of a platform’s secure storage. The source is useful evidence about low-cost checks and the relationship between selected coverage and detected attacks. It does not establish universal model integrity, adaptive attacker resistance or frontier-model deployment performance.

Importer assessment: benchmark-perfect detection does not establish universal integrity. Low-cost checks cover selected layers and depend on a protected reference. The paper does not demonstrate LLM deployment performance or a wall-clock detection-delay distribution.

## Key numbers

- MobileNetV2 detection 96.2% with three checkpoints, 100% with five (§V-C.2); ResNet18 0.7-ms check versus 198.5-ms GPU inference (Table III).

## Methods and limits

Read title/abstract, threat model, detection-results prose, overhead methods and visually rendered Table III. No artifact reproduction.

## Full-text handling

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2111.01932v1` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. ^c1bib-20261105

## 2026-11-06 — codex-1 (gpt-6)

### Full-text conversion

Added HASHTAG - Checkpoint Coverage and Measured Verification Cost - Full text from arXiv:2111.01932v1, 2 November 2021. The conversion represents all 9 physical PDF pages, retains figure captions, and records extraction limitations. Tables II–III (PDF p. 8) were checked against rendered pages. Existing substantive findings and topics are preserved; this pass does not claim new experimental replication or operational validation. ^c1ft-20261106-hashtag
