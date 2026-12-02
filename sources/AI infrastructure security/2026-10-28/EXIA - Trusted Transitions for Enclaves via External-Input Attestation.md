---
type: source
kind: paper
title: "EXIA: Trusted Transitions for Enclaves via External-Input Attestation"
author: ["Huang, Zhen", "Kao, Yidi", "Chen, Sanchuan", "Chen, Guoxing", "Meng, Yan", "Zhu, Haojin"]
issued: 2026
publisher: "Proceedings 2026 Network and Distributed System Security Symposium"
link: "https://www.ndss-symposium.org/ndss-paper/exia-trusted-transitions-for-enclaves-via-external-input-attestation/"
doi: "10.14722/ndss.2026.242421"
original: "https://www.ndss-symposium.org/wp-content/uploads/2026-f2421-paper.pdf"
accessed: 2026-10-28
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-1; imported from dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# EXIA: Trusted Transitions for Enclaves via External-Input Attestation

**Provenance.** Imported from the dot escher 2026-10-28 draft; checked against the original NDSS PDF, its publisher landing page and `bib` DOI output. The PDF's printed page numerals supply the locators below. Tier 2 reflects a specialized known-input prototype result rather than the draft's proposed tier 1; no full-text archive was made.

**Who is behind it.** Huang, Guoxing Chen, Meng and Zhu are affiliated with Shanghai Jiao Tong University; Kao and Sanchuan Chen with Auburn University (title page and publisher byline). These systems-security researchers evaluate their own design. The acknowledgments disclose partial National Natural Science Foundation of China support, and partial Lambda, Inc. support for Kao and Sanchuan Chen (p. 14). This is an NDSS 2026 proceedings paper with acknowledged anonymous reviewers; the implementation, proof and experimental results were not independently replicated here.

## Facts

- EXIA records expected external inputs as a protected cryptographic hash chain and compares it with a locally derived reference (§IV-D, p. 7). Its implemented verification requires that "the verifier must possess full knowledge of all enclave inputs" (§V-D, p. 10). Multi-user use assumes users are willing to share inputs (§IV, p. 5). As of the 2026 proceedings; original design and prototype scope. ^f1
- The threat model assumes "the CPU processor is correctly implemented" and that CPU interrupts are "authentic and unforgeable" (§III-B, p. 4). EXIA components are trusted; transient-execution, microarchitectural side-channel, denial-of-service and physical attacks are outside the evaluated scope (same section). As of 2026; original security assumptions, not empirical guarantees of production hardware. ^f2
- Adopting the prototypes is an integration task: existing VEIL applications can run "after recompilation," with input-function substitution at SDK level (§V-C); the Penglai prototype places its attesting environment in the secure monitor (§VI, p. 10). As of 2026; original implementation description. This is conditional on the specified framework and mediated input path, not evidence that arbitrary existing serving stacks already provide the property. ^f3
- The Penglai evaluation uses "a qemu-system-riscv64 (version 4.1.1) instance" (§VII, p. 10). The 0.47% overhead is for a "124M-parameter version of GPT2" trained in Penglai, batch size one, averaged over 40 epochs (§VIII-A, p. 12); the inference cases instead use LeNet-5 and AlexNet (§VIII-B, p. 12). As of 2026; original setup and prose measurement, not a frontier-model inference benchmark or real RISC-V hardware result. ^f4

## Views

- Huang and coauthors argue that attesting all expected input writes can turn malicious input corruption into a detectable measurement mismatch, reducing the remaining problems to reliability under their assumptions (§§I, IV-E). Their proof expressly "excludes reliability issues" and assumes benign inputs do not violate the design invariants (§IV-E, p. 7). This qualification limits the advertised trusted-transition property. ^v1

## Summary

EXIA adds external-input attestation to enclave execution. Rather than relying only on an initial code measurement, a more privileged environment measures inputs before the enclave processes them and protects the resulting hash chain from compromise of the application. A verifier with the same full input sequence computes a reference and compares it with the reported chain (§§IV–V).

The scheme addresses a specific integrity problem: malicious writes from an untrusted host or privileged software. It depends on trusted CPU enforcement, authentic interrupts and trusted EXIA machinery, and excludes several other attack classes (§III-B, p. 4). Users must know all inputs, either because data are public, they are the sole input provider, or participants agree to share data (§IV, p. 5; §V-D, p. 10). The security proof additionally sets reliability failures aside and assumes benign inputs respect its invariants (§IV-E, p. 7).

The paper implements AMD SEV-SNP/VEIL and Penglai prototypes with SDK or monitor changes and recompilation. Penglai evaluation runs under QEMU (§VII, p. 10). The often portable-looking 0.47% overhead result belongs to training a 124-million-parameter GPT-2 on public tiny-Shakespeare data in that Penglai setup, at batch size one and averaged over 40 epochs (§VIII-A, p. 12). Its inference workloads are LeNet-5 and AlexNet, with the user acting as the verifier (§VIII-B).

This is useful evidence about one way to bind runtime execution to known input sequences. It does not by itself validate an entire model-serving stack, its output semantics, resistance to excluded attacks, or production deployment feasibility at frontier-model scale.

## Key numbers

- 124 million parameters; 0.47% reported overhead for GPT-2 training in Penglai, batch size one, averaged over 40 epochs (§VIII-A, p. 12; ^f4).
- Penglai experiments use QEMU RISC-V 4.1.1 (§VII, p. 10; ^f4); this qualifier travels with the performance claim.

## Methods and limits

- Importer read the original abstract, design/scope, threat model, relevant implementation, setup, case-study, proof-qualification and funding passages. Quoted numerical performance comes from prose, not flattened table values.
- No proof audit, code inspection, artifact run, production deployment check or benchmark replication. PDF figures and unrelated table values were not visually verified.
- The original references to VEIL, Penglai and earlier attacks identify dependencies; those separate works were not read in this import.
