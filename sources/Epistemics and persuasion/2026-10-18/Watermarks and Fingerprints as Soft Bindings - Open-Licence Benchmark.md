---
type: "source"
kind: "paper"
title: "Watermarks and Fingerprints as Soft Bindings for Content Provenance: An Open-Licence Benchmark for Images, Audio and Video"
author: ["Kazempourradi, Seyedmahdi","Mojtahedi, Ramtin","Mohseni, Behrang"]
issued: "2026-10-02"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.04151"
arxiv: "2610.04151"
license: "CC BY 4.0 (arXiv v1)"
accessed: "2026-10-18"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Watermarks and Fingerprints as Soft Bindings for Content Provenance: An Open-Licence Benchmark for Images, Audio and Video

**Provenance.** New open benchmark found through durable-credentials searches; v1 read selectively across protocol, results, discussion, limits and disclosures. https://arxiv.org/html/2610.04151v1 and PDF fetched. Code: https://github.com/Original-Pictures/soft-bindings-benchmark. Importance is its unusually direct treatment of recovery and false binding, not established replication or peer review.

**Who is behind it.** Authors are employed by provenance vendor Original Pictures Technologies. They report no licence/commercial relationship with developers of the evaluated methods. They disclose Claude drafted manuscript, orchestration/analysis code and figures; humans designed/supervised measurements, reviewed code and take responsibility. This is independent of component-method vendors, but not independent of the commercial provenance field.

## Facts

- The benchmark covers "25 image, 7 audio and 7 video configurations" for watermarks, plus 35 fingerprint methods; the image registry reaches 98,985 assets (abstract; §3). As published 2026-10-02 v1; original component benchmark, not actual platform sharing. ^f1
- Across the same attacked image copies, the "union of watermark and fingerprint successes covered 69% of image copies" versus 62%/61% separately (§§6–7 prose). Same as-of; original specific corpus/threshold result, not a guarantee that 69% of everyday credentials survive. ^f2
- Blind TrustMark variants report detections on "5.9 to 15.3%" of unmarked images; expected-payload checks found none in the 85-image corpus (§4.4 prose). Same as-of; original false-positive experiment. The authors explicitly separate theoretical tiny false-match targets from small-sample empirical bounds. ^f3

## Views

- Kazempourradi and colleagues recommend combining complementary watermark and fingerprint evidence and validating a recovered key against the registry. They argue that decoding a syntactically valid payload alone is insufficient for safe binding, and emphasize errors at realistic registry scale. ^v1

## Summary

The paper compares watermarking and fingerprinting under a common protocol with calibrated negatives, source-level uncertainty and licensing constraints. The methods fail differently: their union recovers more attacked image copies than either alone. Watermark decisions also depend strongly on whether a decoder merely finds a codeword or verifies an expected key. Fingerprint results deteriorate with ambiguous near-copies and adversarial changes. The value for C2PA is evidence about the soft-binding component used to rediscover a stripped manifest. It does not evaluate which platform preserves or displays credentials. The watermark corpus is small—85 images, 46 source audio clips and six video clips—and the fingerprint registry is a product-image catalogue. Video bounds are particularly weak. This is a new vendor-authored preprint with extensive disclosed AI assistance; its measurements deserve replication before treating rankings or error rates as stable deployment facts.

## Key numbers

- 25/7/7 watermark configurations and 35 fingerprint methods; registry up to 98,985 images (abstract/§3).
- 69% image union versus 62% watermark and 61% fingerprint (§§6–7 prose), same attacked set.
- 85 unmarked images, 46 audio sources and six video sources; zero observed events do not establish the theoretical low error targets (§4.4).

## Methods and limits

- No social-platform upload/download study; watermark robustness uses routine transformations, not the full adversarial fingerprint attack suite.
- Product-catalogue near-copies, small media subsets and single hardware/cost setup constrain generalization. Numerical facts here come from prose, avoiding flattened-table alignment.
