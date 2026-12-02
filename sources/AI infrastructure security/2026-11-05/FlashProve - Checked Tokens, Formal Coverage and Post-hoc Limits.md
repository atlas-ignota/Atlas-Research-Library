---
type: "source"
kind: "report"
title: "FlashProve: an open-source library for provable inference"
author:
  - "Rinberg, Roy"
  - "Allain, Alex"
  - "Chiesa, Alessandro"
  - "Christ, Miranda"
  - "Dalal, Rahul"
  - "Fenzi, Giacomo"
  - "Mayer, Ben"
  - "Weissenberg, Guy"
issued: "2026-11"
publisher: "Anthropic"
link: "https://www.anthropic.com/document/flashprove-technical-report"
accessed: "2026-11-05"
tier: 1
areas:
  - "AI infrastructure security"
  - "AI security and control"
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
related: "https://www.anthropic.com/research/provable-inference"
---

# FlashProve: an open-source library for provable inference

## Provenance
Primary technical report linked from Anthropic's November 2 research article, identified through the Escher draft. The report's title, byline, opening and implementation/limitations/appendix sections were read on 2026-11-05. This note centers the technical report; the related article, *Progress on provable inference for large language models*, is a companion explanation, not another edition of it.

## Who is behind it
Authors list Anthropic, EPFL, StarkWare, MIT, RESI and Succinct affiliations, including fellowship programs (report p. 1). They developed the system being evaluated, so results are developer-reported. The report distinguishes its author-written text from a separate AI-generated protocol description that the authors say they had not reviewed in detail (p. 17). No independent replication or code audit was performed for this import.

## Facts
- The test uses Llama 4 Maverick, 400 billion parameters and 128 experts, with publicly available 4-bit weights converted to an integer model. Each request contains 1,024 tokens and each proof checks "one token, the one following the prompt" (p. 16). Original prototype evaluation, November 2026. ^f1
- A batch of 24 requests takes about 223 seconds; the reported 110 tokens/second counts all 1,024 processed tokens per request. The authors also checked every reply token with "no measurable difference to the speed"; counting only checked tokens yields 39.1 tokens/second (p. 17). Original evaluation; these are different denominators, not a measured slowdown from 110 to 39.1. ^f2
- The authors say zero knowledge is formally proved for requests individually, but "not yet when they are proved together in a batch" (p. 17). Original stated formal-coverage limit, November 2026. ^f3
- The GPU prover code is "not proved equivalent" to its Lean representation (p. 18). Original implementation limitation; the CPU verifier is also AI-generated and a Lean verifier is offered as an alternative. ^f4
- Post-hoc proving "does not prevent users from being served incorrect responses" (p. 19). The authors also require faithful response logging: an attacker controlling logs could record correct outputs while delivering tampered ones. Original design limitation, November 2026. ^f5

## Views
- Rinberg and coauthors present post-hoc verification as one component of defense in depth. Their reasoning is that a valid proof constrains the computation checked, while serving latency, transcript integrity, executable correctness and leakage before detection remain separate trust boundaries (pp. 18–19). They do not claim those boundaries are solved by the prototype. ^v1

## Summary
FlashProve is a research prototype for cryptographically verifying inference against a commitment to hidden model weights. The authors specify a protocol and security properties in Lean and implement a faster prover and verifier. Their demonstration uses an integer-converted, 4-bit Llama 4 Maverick model on one H100 with host memory holding the weights. A proof certifies a checked next token as the committed model's greedy choice, rather than certifying arbitrary sampled output from any floating-point serving stack.

The implementation section reports a 24-request batch taking about 223 seconds. Its 110-token/second figure counts all processed context tokens; the experiment checking all reply tokens yields 39.1 checked tokens/second under a different denominator (p. 17). Individual requests in the batch wait about five minutes. These denominators matter when comparing proof throughput with generated output or ordinary inference.

The limitations are substantive. Formal zero-knowledge coverage does not yet extend to batched requests. The fast executable code is not proved equivalent to the formal protocol. Proving occurs after responses are served, leaving room for harm before detection, and relies on logs faithfully representing delivered responses. The report supports a concrete progress claim for a constrained prototype while identifying the additional implementation and operational assurances a deployment would require.

## Key numbers
- 400B parameters, 128 experts, 4-bit source weights; 1,024-token requests (p. 16).
- 24 requests in about 223 seconds; 110 processed tokens/s versus 39.1 checked tokens/s under the all-reply-token test; approximately five-minute batched-request wait (p. 17).

## Methods and limits
Developer benchmark and stated formal guarantees, checked against report text. No repository, Lean theorem, executable equivalence, proof file or benchmark was independently executed. The full text is retained for inspection, not as certification of its mathematics or implementation.
