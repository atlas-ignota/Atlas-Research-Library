---
type: source
kind: paper
title: "SILK: Closing the Time-of-Check-to-Time-of-Use Gap in RoT-Protected AI Systems"
author: ["Qi, Ruichen", "Jiang, Xinting", "Dimitrova, Ema", "Luo, Junyi", "Cheng, Quan", "Saligane, Mehdi"]
issued: 2026-08-26
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.26402"
doi: "10.48550/arXiv.2608.26402"
arxiv: "2608.26402"
edition: "arXiv 2608.26402v2, September 1, 2026"
accessed: 2026-10-21
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SILK: Closing the Time-of-Check-to-Time-of-Use Gap in RoT-Protected AI Systems

## Provenance
Imported from the dot escher October 21 draft; checked against the [original v2 HTML](https://arxiv.org/html/2608.26402v2), especially §§3 and 5.2–5.6. The prescribed bibliography lookup verified the work and August 26 first submission; September 1 is the read revision. The arXiv record supplies the arXiv DOI and links both versions.

## Who is behind it
Brown University researchers evaluate their own hardware design. The Office of Naval Research funded the work and Google Research provided cloud credits. This is an academic prototype and analytical security argument, without independent hardware validation or a deployed-datacenter record.

## Facts
- Under the reference full-coverage setting, 114/114 CNN attack trials that change the protected integer-weight stream "are detected" (§5.2). Six additional cases are excluded because quantization leaves their protected stream unchanged. As reported September 1, 2026; original functional experiment. Zero misses in this suite is not the analytical forgery bound. ^f1
- A separate construction-aware single-byte experiment reports "54 evasions" in 8 million trials, approximately 6.8 × 10^-6 (§5.3). As reported September 1, 2026; original Monte Carlo result for the stated configuration, not a contradiction of f1's different suite. Smaller theoretical probabilities fall below the experimental resolution. ^f2
- The reference pipelined checker reaches 756 MB/s post-place-and-route (Table 3); "in the end-to-end prototype" it operates at 725 MB/s, meeting 90.6% of an approximately 800 MB/s demonstration requirement (§5.5). As reported September 1, 2026; original FPGA study. Table 3's pipe_16 row and MB/s column were checked directly; the integrated rate is separately stated in prose. Caliptra firmware runs on the Zynq processing system. ^f3
- In partial-coverage configurations, "some byte positions are no longer covered" by the formal guarantee (§5.6). The threat model trusts the provider, keys, checker and post-verification compute-side buffer, and excludes maliciously authorized models, key compromise, checker faults and corruption after verification (§3). As of September 1, 2026; original stated guarantee boundary. ^f4

## Views
- Qi and coauthors argue that load-time model authentication leaves a gap along a mutable weight-delivery path. They propose checking the final stream before compute and gating commitment on verification; their guarantee is conditional on cryptographic and trusted-component assumptions (§§3–4, 6). This is model-integrity protection, not an assessment of whether an authorized model is safe. ^v1
- The authors describe lower-precision deployment as a tradeoff between preserving numerical quality and maintaining check coverage. Partial coverage does not inherit the full-coverage guarantee (§5.6). ^v2

## Summary
SILK embeds keyed integrity information in low-order quantized-weight bits and verifies the ordered stream at the final boundary before computation. It addresses an integrity gap that remains when an authenticated model subsequently crosses mutable memory and data-movement components. The proposed commitment gate prevents rejected weights from being released into the trusted compute-side buffer.

The functional and probabilistic evaluations answer different questions. The CNN suite detects all 114 trials that actually change the protected stream; six unchanged-quantization cases are outside that denominator (f1). A separate, much larger Monte Carlo experiment observes 54 evasions in eight million trials for a particular single-byte setting (f2). The theoretical security argument concerns affected checks under a secure pseudorandom function; it should not be replaced by an empirical claim of zero possible evasion.

The implementation evidence is likewise configuration-specific. The post-route checker rate is 756 MB/s, while the integrated demonstration operates at 725 MB/s against a roughly 800 MB/s requirement (f3). Those are distinct endpoints. The source demonstrates a prototype weight-stream boundary, not compatibility with every accelerator, a datacenter rollout or end-to-end behavioral safety.

The trusted base is substantial: the authorizing provider, protected key, checker, authenticated context and downstream buffer remain assumptions. Lower-density settings weaken coverage; once coverage is partial some bytes fall outside the formal guarantee (f4). The source is useful for assessing exactly where runtime integrity enforcement occurs and what must remain trustworthy around it.

## Key numbers
- Functional suite 114/114 changed-stream trials detected; six unchanged cases excluded (§5.2; f1).
- Separate single-byte experiment: 54/8,000,000 evasions (§5.3; f2).
- Checker 756 MB/s versus integrated prototype 725 MB/s; demonstration requirement about 800 MB/s (§5.5, Table 3; f3).

## Methods and limits
Read threat model, mechanism overview, functional/security-result prose and deployment limitations, plus Table 3's original cells and funding statement. Did not verify proofs, figure images, model-quality table rows, all appendices, RTL or artifacts. The draft's perplexity claim was not independently imported. Tier 2 retains the configuration, trusted-base and prototype limits; no full-text archive selected.
