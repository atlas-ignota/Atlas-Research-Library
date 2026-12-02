---
type: "source"
kind: "paper"
title: "ZK-APEX: Zero-Knowledge Approximate Personalized Unlearning with Executable Proofs"
author: ["Maheri, Mohammad M","Cotterill, Sunil","Davidson, Alex","Haddadi, Hamed"]
issued: "2025-12-09"
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.09953"
original: "https://arxiv.org/html/2512.09953v2"
doi: "10.48550/arXiv.2512.09953"
arxiv: "2512.09953"
version: "v2, 2026-04-14"
accessed: "2026-10-16"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Unlearning robustness and capability recovery"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot escher 2026-10-16/ZK-APEX - Zero-Knowledge Approximate Personalized Unlearning with Executable Proofs.md"
---

# ZK-APEX: Zero-Knowledge Approximate Personalized Unlearning with Executable Proofs

## Provenance

Escher draft checked against arXiv v2, §§3–6 and Appendix H; conference abstract/PDF also inspected. Identifier helper verifies the initial preprint date; v2 is April 14, 2026. Proofs and implementation not independently validated.

## Who is behind it

Maheri, Cotterill, Davidson and Haddadi are affiliated with Imperial College London and LASIGE/Universidade de Lisboa. Acknowledgments identify UKRI, EU CHIST-ERA and Portuguese FCT support. They evaluate their own framework.

## Facts

- The scope states "We do not address secure erasure" (§3, v2). Original 2026-04-14 formulation; prior weight archives can persist. ^f1

- The guarantee states "Semantic forgetting is not a cryptographic guarantee" (§3, v2). Original formulation as of 2026-04-14; proof acceptance concerns the committed procedure. ^f2

- ViT proof costs are about two hours proving, 401.5 MB and ten minutes verification (Table 1, v2); Appendix H specifies "one client proof per window". Original evaluation, 2026-04-14. Row/column alignment checked in structured HTML; PDF screenshots unavailable. ^f3

## Views

- The authors propose sparse masks with curvature compensation, with Halo2 proofs certifying transformations. Forgetting quality remains empirical, and later usage must be tied to the certified output. ^v1

## Summary

ZK-APEX links an approximate unlearning operation to commitments and executable proofs. Its explicit scope separates performing an agreed transformation from demonstrating semantic forgetting or erasing earlier checkpoints. Evaluations cover ViT-B/16 and OPT-125M. The model-wide proof costs reported for ViT apply to one client/window, not automatically every deletion request. Phone experiments concern individual blocks and comparator totals are scaled estimates. Future predictions and updates must use the certified commitment, which remains a deployment requirement rather than a demonstrated retirement service.

## Key numbers

- ViT: 2.0±0.1 h proving; 401.5±1.4 MB proofs; 10.0 min verification (Table 1).

## Methods and limits

Pre-established commitments assumed; complete proofs, figures and code not independently audited. No evidence that off-protocol archival weights cannot be deployed.

## Versions

[MLSys 2026 version](https://proceedings.mlsys.org/paper_files/paper/2026/hash/148865706acbd18627d3fc15cc3f3b93-Abstract-Conference.html); [read arXiv v2](https://arxiv.org/html/2512.09953v2), revised 2026-04-14. Initial preprint publication is 2025-12-09, as verified by bib. Conference and preprint are versions of one work.
