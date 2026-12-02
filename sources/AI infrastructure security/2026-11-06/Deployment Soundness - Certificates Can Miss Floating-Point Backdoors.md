---
type: source
kind: paper
title: "No Soundness in the Real World: On the Challenges of the Verification of Deployed Neural Networks"
author:
  - Szász, Attila
  - Bánhelyi, Balázs
  - Jelasity, Márk
issued: 2025-06-01
publisher: arXiv
link: http://arxiv.org/abs/2506.01054
arxiv: "2506.01054"
accessed: 2026-11-06
license: CC BY-SA 4.0
tier: 1
areas:
  - AI infrastructure security
  - AI security and control
topics: ["Failures at formal verification boundaries"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# No Soundness in the Real World: On the Challenges of the Verification of Deployed Neural Networks

## Provenance

Original arXiv v1 (1 June 2025), found in the dot draft. PDF result tables were visually checked and original HTML was read for a complete licensed transcription. Other edition: PDF https://arxiv.org/pdf/2506.01054v1; HTML https://arxiv.org/html/2506.01054v1. Verifier artifacts were not executed.

Read edition: [https://arxiv.org/pdf/2506.01054v1](https://arxiv.org/pdf/2506.01054v1).

## Who is behind it

University of Szeged; Jelasity also HUN-REN–SZTE Research Group on Artificial Intelligence. Acknowledgements (printed p.9) disclose EU/Hungarian AI National Laboratory funding and PIA Project with Continental Autonomous Mobility Hungary. Authors construct and evaluate their own attacks; no independent replication performed.

## Facts

- Constructed MNIST backdoors are tested on the first "100 examples" from the test set with infinity-norm robustness radius 0.1. They exploit deployment precision or operation order; this is a counterexample study rather than a population failure rate. (8.1; Table 3, p.9; C.2, p.17). As of 2025-06-01; original author research/account. ^f1
- CPU MIPVerify using 64-bit precision returns "97 safe answers" against a backdoor triggered by 32-bit execution. Table 3 tests eight verifier methods in ten configurations; every precision-attack cell is unsound. (C.2.1, p.17; Table 3, p.9). As of 2025-06-01; original author research/account. ^f2
- Order2 activates only in batch-one Flux GPU among eight deployment settings; Order3 activates in none. The authors call Order3 "an exception" whose triggering expression trees are rare, so it is not an observed activation in those settings. (8.2.2; Table 2, p.8). As of 2025-06-01; original author research/account. ^f3
- The work "does not include any proposals" for implementing practically sound verifiers. Its CPU/GPU and batch-size tests expose a gap but do not supply a correction or successful corrective retest. (9 Conclusions and Limitations, p.9). As of 2025-06-01; original author research/account. ^f4

## Views

- Szász, Bánhelyi and Jelasity argue verification must bound the behavior of the deployed computation, including precision, rounding and expression order. They expect strong deployment assumptions to be needed for tractability; deterministic environments help only when their details enter the verified object. This is their assessment, not a demonstrated implemented remedy. ^v1

## Summary

The paper distinguishes a real-arithmetic model of a neural network from its actual floating-point deployment. A verifier can correctly bound the former while missing behavior introduced by precision and operation order in the latter. The authors provide formal examples for interval and related analyses, then construct backdoors that detect features of an execution environment and change model behavior. The issue is the object being verified, rather than simply using insufficient arithmetic precision inside a verifier.

Experiments use modified MNIST classifiers, the first 100 test examples and eight verifier methods in ten configurations (Table 3). MIPVerify returns 97 safe answers for a precision-triggered backdoor (Appendix C.2.1). Deployment tests cover CPU/GPU implementations and batches of one or ten. Order2 activates only under one tested setting; Order3 never activates in the evaluated deployments, although the authors argue its possible expression orders still challenge a general soundness claim (Table 2).

The source provides constructed counterexamples and a historical configuration comparison, not an estimate of real-world verifier failures. Deployment library versions are documented, while verifier releases/commits are not. The conclusion proposes targeting deployed semantics but supplies no implemented practically sound verifier or post-fix validation.

## Key numbers

- 100 MNIST examples; radius 0.1 in infinity norm; eight verifier methods in ten configurations (Table 3).
- 97 incorrect safe answers from MIPVerify against the precision backdoor (C.2.1).

## Methods and limits

- Constructed small classifiers and specific historical libraries/hardware; do not generalize to every current verifier.
- Rare possible operation orders and observed activation in the eight tested deployments are different evidential claims.
