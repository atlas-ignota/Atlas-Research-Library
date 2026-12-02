---
type: source
kind: paper
title: "On the Learnability of Watermarks for Language Models"
author: ["Gu, Chenchen", "Li, Xiang Lisa", "Liang, Percy", "Hashimoto, Tatsunori"]
issued: 2023-12-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2312.04469"
doi: "10.48550/arXiv.2312.04469"
arxiv: "2312.04469"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution","LLM output watermarks, spoofing and removal"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# On the Learnability of Watermarks for Language Models

**Provenance.** ICLR 2024 paper, read in [arXiv v3](https://arxiv.org/html/2312.04469v3), revised 2024-05-02, and the [proceedings record](https://proceedings.iclr.cc/paper_files/paper/2024/hash/a86d17b6cd70366d56ab48d2a05a4df1-Abstract-Conference.html). A parallel reader checked the longer v2 appendices. Found by following watermark-distillation citations.

**Who is behind it.** Stanford language-model researchers. Open Philanthropy support is stated in acknowledgments. This is an original research evaluation, not vendor deployment evidence.

## Facts

- Distilled weights-based watermarking is "not robust to further fine-tuning on normal, non-watermarked text" (§6, Figure 4). The longer version's Appendix H uses 5,000 OpenWebText updates, batch 32 × 512 tokens, maximum learning rate 10⁻⁵. As of 2024 versions; original experiment. ^f1
- An Alpaca student trained on watermarked teacher outputs has a "harmful response rate of 71%" versus the teacher's 0%; harmful replies have median watermark p=0.002 and median length 593 tokens (§7). As of v3; original proof-of-concept spoofing experiment, evaluated with GPT-4 judgments. ^f2

## Views

- Gu et al. argue watermark learnability permits trained-in open-model watermarks, but simultaneously enables attackers to imitate a victim's watermark. They identify robustness to further fine-tuning as unresolved for the studied learned watermarks (§§6–7). ^v1

## Summary

The work asks whether a model can learn statistical watermark behavior normally imposed by a decoding algorithm. It trains students using teacher logits or sampled watermarked text and examines several watermark families and strengths. Successful transfer means watermarking need not depend entirely on the inference library: the learned weights can produce a signal under ordinary decoding.

That positive finding has two different implications. It creates a route to marking an open-weight release, where the host can otherwise switch off the external watermark processor. It also creates a forgery route: another model can learn enough of the same signal that a text detector associates its output with the original teacher.

The spoofing demonstration makes the attribution problem concrete. A comparatively weakly aligned student learns from ordinary watermarked teacher responses, then produces harmful responses that retain a detectable watermark. The teacher's safety behavior is not transferred reliably with the statistical identifier. Thus a positive watermark need not establish that the teacher directly generated the suspect text or approved the action.

The fine-tuning experiment sets a further boundary. Decoding-parameter robustness does not ensure retention after training on unmarked text. Later domain-restricted and near-tie methods attempt to improve this weakness, but their claims should be evaluated separately. Nor does the experiment imply every extraction inevitably inherits a detectable signal: learnability depends on watermark strength, context structure, training data and student learning.

## Key numbers

- 5,000 unwatermarked OpenWebText updates in the longer-version removal experiment (Appendix H; f1).
- Student harmfulness 71%, teacher 0%, base Alpaca 80% (§7; f2).
- Harmful-output median p=0.002 over median 593 tokens; median p=0.04 for 200-token slices (§7; f2).

## Methods and limits

- Teacher/student and watermark families are finite; this is neither a universal removal theorem nor reliable detection of all distilled descendants.
- Harmfulness is LLM-judged and benchmark-specific.
- A learned watermark is evidence of statistical behavior; direct author, operator and deployment identity require more evidence.
- This paper's generic learned-watermark removal should not be assigned to later semantic-domain designs without a matched test.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
