---
type: "source"
kind: "paper"
title: "Integrity of peer-to-peer distributed LLM inference under malicious nodes"
author: ["Cihangiroglu, Mert","Nocera, Antonino"]
issued: 2026-07-21
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.19490"
doi: "10.48550/arXiv.2607.19490"
arxiv: "2607.19490"
original: "https://arxiv.org/html/2607.19490v1"
edition: "arXiv v1, 2026-07-21"
accessed: 2026-10-27
license: "Wrapper CC BY-NC-ND 4.0; article states CC BY 4.0 (conflict)"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Integrity of peer-to-peer distributed LLM inference under malicious nodes

## Provenance
Imported the Escher draft; exact arXiv v1 experimental-result and limitation prose checked. The detailed results qualify the broader abstract headline, so the note uses the configuration-specific result.

## Who is behind it
University of Pavia researchers Mert Cihangiroglu and Antonino Nocera evaluate their own detector. This is a small-model preprint with author-run experiments; funding not established in the sampled text.

## Facts

- The full detector reports AUROC 1.000 at the modeled noise floor across "72 factorial configurations" (sections 5 and 5.1). The 408 total configurations also include ablations and substudies, rather than 408 uniformly perfect full-detector results. Original study, 2026-07-21. ^f1

- At synthetic benign noise 0.2, Pythia-160M reaches AUROC 0.46, "near chance" (section 5.4). Original noise-sweep report, 2026-07-21; this is a detector-ranking endpoint, not end-to-end harm prevention. ^f2

## Views

- The authors propose measured heterogeneous-hardware noise profiling and adaptive-adversary tests (section 6). They explicitly leave attackers that probe the detector or distinguish canaries from real traffic untested. ^v1

## Summary
The method inserts secret canary inputs with stored reference activations into a peer-to-peer inference pipeline and ranks shards by mismatch. Its reported success depends on separating malicious perturbation from the modeled benign noise floor. The full detector succeeds across 72 factorial configurations, whereas the larger 408-configuration count includes negative controls, ablations and noise/depth/frontier substudies. The noise sweep supplies an explicit failure boundary: Pythia-160M ranking falls near chance at synthetic noise 0.2. Section 6 limits the model scale to 124M-410M parameters and acknowledges that Gaussian noise is not a measured heterogeneous consumer-hardware pool. Attackers also tamper on every query and do not adapt to detector observations. These restrictions matter for applying the result to real volunteer inference networks. Statistical detection against this attacker family is not a cryptographic proof of correct execution or evidence that rogue model deployments can be contained.

## Methods and reading limits
Selected sections 4-6 and metadata checked. Numbers above come from result prose, not flattened table cells. Figures, preregistration, code and actual distributed deployment not independently audited. Wrapper licence says CC BY-NC-ND 4.0 while article text says CC BY 4.0; conflict retained.
