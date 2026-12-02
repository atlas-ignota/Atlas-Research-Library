---
type: source
kind: "paper"
title: "MAGS: Multi-agent Auto-formalization Guarantees Safety for Agentic Outputs"
author: ["Wu, Albert","Roberts, Nicholas","Huang, Tzu-Heng","Lin, Haoran","Friedman, Gil","Cho, Sungjun","Orlanski, Gabriel","Sala, Frederic"]
issued: "2026-09-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.19391"
arxiv: "2609.19391"
license: "CC BY 4.0"
tier: 1
bib: "verified"
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
retracted: false
status: unreviewed
standing: noncanonical
---

# MAGS: Multi-agent Auto-formalization Guarantees Safety for Agentic Outputs

## Provenance
Primary [HTML v1](https://arxiv.org/html/2609.19391v1) and PDF read through fetch-source, particularly §§3–5 and Tables2–4. Found while searching AI-proof admission and compile-back rules; arXiv bibliography verified.

## Who is behind it
University of Wisconsin–Madison and Princeton researchers evaluating their own multi-agent system. A preprint, without independent reproduction in this reading; no linked executable artifact was identified.

## Facts
- All 220 tasks produce Dafny-verified outputs, but "only 82/100 verified outputs" in the terminal domain pass the external SecCodePLT security oracle (§4.1, Table 2). Authors attribute 18 failures to omitted privileged-access/concurrency semantics. Original experiment, September 2026. ^f1
- Audits cover a random "20%" of generated semantics; every library must accept three safe and reject three unsafe independently generated probes (§3.1). Original workflow, September 2026. ^f2
- Frozen semantics and deterministic checks ban assumptions, axioms and disabled verification; environmental expectations execute at runtime (§3.2: "Deterministic checks reject proof-bypassing constructs"). Original design, September 2026. ^f3
- Dafny compilation is followed by API-symbol substitution; guarantee transfer is conditional: "when the mapping preserves the formalized API semantics" (§3.2). Original scope statement, September 2026. ^f4
- Initially all 20 robot policies pass safety checks but none preserve functionality; added task-success steering raises preservation from "0/20 to 11/20" (§4.3, Table 4). These success constraints are not part of the formal safety certificate. Original experiment, September 2026. ^f5

## Views
- Wu et al. conclude that specification coverage and fidelity limit practical safety, even with sound verification (§§4.3–5); confidence not quantified. They present frozen reusable semantics and external evaluations as complementary controls. ^v1

## Summary
MAGS generates API semantics from documentation, uses critics and partial human review, freezes these libraries, then translates programs to Dafny and searches for annotations or repairs. Agents cannot inspect held-out tests or weaken already-frozen semantics. The intent is to constrain proof generation while preserving executable functionality.

The paper provides a useful within-study failure denominator. Every task verifies, yet 18 of 100 terminal programs fail external security tests. This is not a Dafny or solver soundness failure: the authors identify missing semantic effects in the API models. Robotics demonstrates a second gap. Safe inactivity can satisfy the safety specification while failing the intended manipulation task. Added task-success steering improves a bounded functional test metric but does not prove task success.

The translation and compile-back path also contains assumptions. A critic checks translation faithfulness, while deterministic API substitution is claimed to preserve guarantees only when its mapping agrees with formalized semantics. Determinism alone is not a correctness proof of that mapping. The study therefore supplies evidence for external testing and a counterexample to interpreting successful verifier acceptance as unconditional real-world safety.

## Key numbers
- Dataset: 100 CUDA kernels, 100 terminal programs, 20 robotic policies (§4).
- Formal verification: 100/100, 100/100, 20/20; external safety: 100/100, 82/100, 20/20 (Table 2).
- Functional preservation: CUDA100/100; terminal100/100; robotics0/20 initially,11/20 after steering (§4.3).
- Ten held-out functional tests per sample; 25 total agent calls; eight solver seeds; 500-second timeout per verifier attempt (§§3.2,4).

## Methods and limits
Own-system benchmark, no independent regeneration here. Functional suites are bounded and themselves AI-generated; they are not semantic-equivalence proofs. API-model auditing is partial. No independent certification of Dafny-to-SMT encoding, compiler, or API substitution, and no measured malicious-proof acceptance campaign. These denominators apply to this benchmark and its specified oracles, not verified software generally.
