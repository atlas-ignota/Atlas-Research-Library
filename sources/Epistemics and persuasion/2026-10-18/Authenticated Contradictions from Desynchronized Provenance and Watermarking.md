---
type: "source"
kind: "paper"
title: "Authenticated Contradictions from Desynchronized Provenance and Watermarking"
author: ["Nemecek, Alexander","He, Hengzhi","Cheng, Guang","Ayday, Erman"]
issued: "2026-03-02"
publisher: "arXiv"
link: "https://arxiv.org/abs/2603.02378"
arxiv: "2603.02378"
license: "CC BY 4.0 (arXiv v2)"
accessed: "2026-10-18"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Authenticated Contradictions from Desynchronized Provenance and Watermarking

**Provenance.** Technical demonstration found through soft-binding/security citation searches. Read v2 (2026-04-18), https://arxiv.org/html/2603.02378v2, especially §§4–6. Same work also appears in CVPR workshop proceedings; not a separate measurement.

**Who is behind it.** Case Western Reserve University/UCLA researchers. The authors control the signer, watermarking system and proposed cross-layer detector. Their terminology authenticated fake describes a semantic-omission attack; it must not be mistaken for a forged trusted manufacturer's signature.

## Facts

- The experiment generates 500 SDXL images and adds Pixel Seal 256-bit watermarks (§§4.1–4.2). Signing uses "a self-signed ECDSA P-256 certificate chain" (§4.3). As reported in April 2026 v2; original controlled image experiment with untrusted research certificates. ^f1
- All 500 misleading-template outputs retained a valid manifest and detectable watermark (§5.1); in the displayed verifier example "the only warning raised concerns the certificate issuer, which is unrecognized" (§5.1). Same as-of; original result with an important visible trust limitation. ^f2
- The JPEG, crop/resize and simulated-screenshot variants apply perturbations "before signing" (Table 1; §4.4). Same as-of; original methods. These variants do not show an already attached manifest surviving those transformations. ^f3

## Views

- Nemecek and colleagues call disagreement between a human-edited manifest and an AI-origin watermark an integrity clash and advocate checking both layers together. Human editing and AI origin can both be true; the demonstrated issue is misleading incompleteness and missing cross-layer checks, rather than inherently contradictory cryptographic facts. ^v1

## Summary

The experiment shows that technically valid provenance may omit the AI origin of watermarked content. Researchers sign the same watermarked images using templates that differ in action, software-agent and source-type disclosures, then compare independent manifest and watermark outputs. Their proposed joint audit resolves the constructed conflict states. The certificate is self-signed, however, and the verifier warns about its unrecognized issuer. The pipeline does not compromise an accredited camera or prove that production platforms accept the result as trusted. The authors' broad interpretation of permissive disclosure also needs version qualification: C2PA 2.4 implementation guidance §3.1.2 calls for source-type information at creation. The robust result here concerns omissions and independent layers in the tested implementation, not a universal absence of AI-disclosure requirements.

## Key numbers

- 500 base SDXL images; three perturbations applied independently before re-signing (§4.4).
- 3,500 images across constructed audit states and robustness variants (abstract/§5); controlled classification benchmark, not social-platform exposure.

## Methods and limits

- One watermark family, image-only, controlled templates, self-signed certificate and no platform upload.
- Guidance comparison: https://spec.c2pa.org/specifications/specifications/2.4/guidance/Guidance.html §3.1.2; do not adopt the paper's broad standard claim without version/context checking.
