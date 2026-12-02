---
type: source
kind: paper
title: "SELF: A Robust Singular Value and Eigenvalue Approach for LLM Fingerprinting"
author: ["Zhang, Hanxiu", "Zheng, Yue"]
issued: 2025-12-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.03620"
doi: "10.48550/arXiv.2512.03620"
arxiv: "2512.03620"
accessed: 2026-10-12
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# SELF: A Robust Singular Value and Eigenvalue Approach for LLM Fingerprinting

**Provenance.** Original preprint, read in [v1](https://arxiv.org/html/2512.03620v1), including transformation proofs and false-claim/distribution-fusion appendices. Found by following HuRef's successors and attack literature. [Official code](https://github.com/HanxiuZhang/SELF_v2) is an associated version, not separate evidence.

**Who is behind it.** Chinese University of Hong Kong, Shenzhen researchers. Original proposal and self-evaluation in model-IP protection; independent reproduction or deployed adoption was not verified.

## Facts

- In the authors' HuRef false-claim experiment, "feature vector similarity increased from 28% to 95% after 100 generations" (Appendix B), between unrelated Llama2-7B and Qwen1.5-7B with optimized input. As of v1; original attack, not a generic defeat of every HuRef implementation. ^f1
- On "Distribution Merging", SELF scores FuseLLM's Llama2 weight base 0.9949 but OpenLlama2 and MPT contributors 0.0174 and 0.0051 (Appendix C/Table 7). As of v1; original SELF measurements. Comparison-method entries are reused from [REEF](https://openreview.net/forum?id=SnDmPkOJ0T), whose original paper was not independently read here; its linked page returned a browser-verification challenge. ^f2

## Views

- Zhang and Zheng argue fingerprints derived solely from weight-matrix invariants avoid input-dependent false claims and survive specified coordinate transformations. They explicitly recognize failure to recover distribution-fusion contributors; their claim concerns weight-derived relationships, not all ways knowledge can enter a model (§4, Appendix C). ^v1

## Summary

SELF computes singular values and eigenvalues of products of attention-weight matrices. Coordinated invertible transformations cancel within those products, while coordinate permutations preserve the relevant spectra. The paper proves invariance for specified function-preserving transformations and uses a trained similarity network to compare resulting fingerprints.

This is a different access regime from output-only fingerprinting. An investigator needs the actual suspect weights, so the method can be relevant after seizure, voluntary disclosure or accessible release. It cannot force an uncooperative API host to expose its internals.

Its two consequential results concern attribution error in opposite directions. The authors optimize inputs to inflate an earlier HuRef feature comparison between unrelated models, demonstrating a possible false ownership claim within that tested construction. Their proposed weight-only approach removes this particular input manipulation route.

Conversely, the model-fusion appendix shows incomplete teacher attribution. Weight merging preserves strong matches to contributing weight models, while combining output distributions does not leave equally strong spectral traces from every contributor. SELF identifies the initialization base of FuseLLM but not the other distribution contributors. That limitation illustrates why detecting a distilled model's weight ancestor and identifying its teacher are different scientific targets.

The learned similarity score supports classification within the tested setup; its decimal value is not a calibrated probability that piracy occurred. Nor do mathematical invariance proofs cover all adversarial modifications of the weights.

## Key numbers

- HuRef selected-feature similarity 28%→95% after 100 input-search generations (Appendix B; f1).
- FuseLLM SELF similarities: Llama2 0.9949, OpenLlama2 0.0174, MPT 0.0051 (Table 7; f2).

## Methods and limits

- Main evaluation uses Llama2-7B and Qwen2.5-7B target families; SimNet uses known offspring and augmentation.
- Trusted white-box access is assumed (§4.1). No malicious-host output protocol is supplied.
- Similarity-network calibration and unseen-family transfer need further evaluation.
- The HuRef result is an original claim by a competing-method paper, not an independently replicated finding.
- Spectral identification cannot alone establish output-teacher ancestry, licensing violations, operator identity or causal contribution to capabilities.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
