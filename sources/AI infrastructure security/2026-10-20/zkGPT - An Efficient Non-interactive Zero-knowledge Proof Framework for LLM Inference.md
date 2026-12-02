---
type: "source"
kind: "paper"
title: "zkGPT: An Efficient Non-interactive Zero-knowledge Proof Framework for LLM Inference"
author: ["Qu, Wenjie","Sun, Yijun","Liu, Xuanming","Lu, Tao","Guo, Yanpei","Chen, Kai","Zhang, Jiaheng"]
issued: "2025-08"
publisher: "USENIX Association, 34th USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity25/presentation/qu-zkgpt"
original: "https://www.usenix.org/system/files/usenixsecurity25-qu-zkgpt.pdf"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# zkGPT: An Efficient Non-interactive Zero-knowledge Proof Framework for LLM Inference

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/zkGPT - An Efficient Non-interactive Zero-knowledge Proof Framework for LLM Inference.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.usenix.org/conference/usenixsecurity25/presentation/qu-zkgpt); this is a source reading, without experimental replication.

## Who is behind it

NUS/HKUST authors’ evaluation. Original §§2.1,4.1,4.3–4.4,7,9.3,A–C read; artifacts, replication and deployment validation unverified.

## Facts

- The prover makes a weight commitment once and reuses it across users, while commitments to user-dependent intermediate results and lookup queries are computed separately. Exact excerpt: "The commitment to weight is done once in preprocessing" (section 4.4 Putting everything together). As of 2025-08. Original protocol description. ^f1
- The authors explicitly say reliance on quantization prevents directly proving floating-point neural-network inference. Exact excerpt: "unsuitable for directly proving the floating-point inference" (section 9.3 Limitations of zkGPT, printed p.2058). As of 2025-08. Original authors' stated limitation. ^f2

## Views

- The authors propose optimized arithmetic/lookup proofs, constraint fusion and circuit squeezing to reduce the cost of proving quantized LLM inference. ^v1

## Summary

zkGPT combines GKR arithmetic proofs, Lasso lookup checks and polynomial commitments with optimizations for linear and nonlinear LLM layers. The protocol treats the input embedding as public and reuses a commitment to the model weights, while committing user-dependent witnesses separately. The implementation uses Hyrax commitments and BN254, and the experiment quantizes values at Q=16. The abstract reports proving GPT-2 inference in under twenty-five seconds; this pass did not independently verify the detailed benchmark table alignment or completion scope. The authors explicitly identify quantization as preventing direct proof of floating-point inference. This is useful evidence for proving an encoded computation, with input/output binding and the intended model checkpoint still needing clear specification.

## Methods and limits

Publisher landing and PDF cover/byline, abstract/introduction, section 4.4 protocol, section 7.1 implementation/quantization and section 9.3 limitations; appendix protocol opening definition; table layout unverified.

Author-run CPU experiments; no replication, numerical-equivalence proof or deployed service audit. Detailed performance tables and complete proof were not independently audited. Section 4.4 says zero-knowledge masking can be incorporated; do not assert separately benchmarked masking overhead. Public input is an embedding and protocol output an output embedding, so rendered-text and full-service coverage need separate evidence.

## Import checks and corrections

- Use publisher byline and conference cover dates August 13-15, 2025; no exact publication day established.
- Omit detailed 21.8s/0.35s/101KB table claims unless parent checks row/column alignment.
- No mathematical critique asserted; limitations retained are source-backed or explicit read limits.

**Full-text handling.** Retained the freely published source under the library reproduction default; no restrictive notice was found in the checked edition.

## Source and versions

- https://www.usenix.org/conference/usenixsecurity25/presentation/qu-zkgpt
- https://www.usenix.org/system/files/usenixsecurity25-qu-zkgpt.pdf
