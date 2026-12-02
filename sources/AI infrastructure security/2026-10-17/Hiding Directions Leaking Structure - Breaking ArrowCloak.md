---
type: source
kind: paper
title: "Hiding Directions, Leaking Structure: Breaking ArrowCloak through Low-Rank Structure"
author: ["Liu, Beijie","Ouyang, Junyi","Xu, Haoxuan","Ulitzsch, Vincent Quentin","Yu, Potung","Zhao, Yajie","Li, Mengyuan"]
issued: "2026-08-21"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.21615"
arxiv: "2608.21615"
license: "CC BY 4.0"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Hiding Directions, Leaking Structure: Breaking ArrowCloak through Low-Rank Structure

**Provenance.** Original arXiv v1 preprint, found by forward search from [[Game of Arrows]]. Read threat model, attack, experiments, timing and reference-checkpoint limitations. Bib verified title/byline/date. Table results checked against structured original HTML.

**Who is behind it.** USC/MIT authors develop ArrowRevelio against Wang and colleagues' ArrowCloak defense. This is a preprint and authors' controlled evaluation, not a deployed-system incident or independent benchmark replication.

## Facts

- The attacker requires the "exact public checkpoint" underlying the protected model (§IV-A, p.5), exposed obfuscated GPU weights and architecture/metadata. It needs neither TEE access, victim queries nor fine-tuning data (Introduction, p.2). As of 2026-08-21; original access model. ^f1
- "SVD" identifies the shared low-rank mask subspace; global assignment recovers permutations and coefficient fitting reconstructs weights (§§IV–V). Tests include ViT-B/16, BERT-base, GPT2, ViT segmentation and SD2.1 LoRAs; total parameter counts are not uniformly supplied. No frontier LLM is tested. As of 2026-08-21; original source. ^f2
- The full BERT-base/SST2 attack takes "11.531 seconds at r = 1" (§VI-E, p.12),17.170s at rank 32, on a 16-core EPYC9115 plus RTX6000 (§VI-A). This is a measured complete reconstruction case, not just one SVD primitive. As of 2026-08-21; original source. ^f3
- Classification agreement is 94.39–99.54% (reported endpoint "99.54"), task accuracy stays within 1.59 percentage points, and permutation recovery99.92–100% (§VI-B, pp.10–11). BERT victim accuracy 91.63%, reconstructed91.86%, agreement99.54% (TableII). Original, row alignment checked against HTML. As of 2026-08-21; original source. ^f4
- An independently pretrained same-architecture GPT2 reference yields "0.09%" permutation recovery and 51.83% recovered task accuracy, versus 100% permutation recovery and 91.06% accuracy with the exact parent (Appendix C, pp.16–17). The public-parent identity assumption therefore materially changes success. As of 2026-08-21; original source. ^f5
- Rank 512 masking lowers BERT agreement to "48.05%"; the authors' correction-cost analysis approaches shielding all protected matrix multiplications at high rank (Appendix C). These are a mitigation tradeoff and a restricted experimental result, not a proof that every rank remains breakable. As of 2026-08-21; original source. ^f6

## Views

- Liu and colleagues argue that hiding vector direction still leaves shared low-rank structure, enabling algebraic recovery without acquiring labels. Their result challenges ArrowCloak's tested protection, conditional on the correct public ancestor and masking regime. ^v1

## Summary

ArrowRevelio is a direct successor attack on the replacement defense proposed in Game of Arrows. Unlike ArrowMatch's labeled-data adjustment, it uses the exact public parent and exposed obfuscated weights alone. Low-rank mask removal, permutation assignment and coefficient fitting recover functionality in selected model/task pairs.

The BERT example's approximately 12-second reconstruction is a concrete stolen-weight usability budget. It must remain attached to model size, rank and reference availability: a different pretrained checkpoint largely defeats matching, and high-rank masking reduces recovery at substantial trusted-computation cost. This is more specific and useful than saying weight obfuscation is universally broken.

## Key numbers

- BERT/SST2 full attack11.531s at rank 1;17.170s at rank 32.
- Classification agreement94.39–99.54%; permutation recovery99.92–100%.
- Mismatched GPT2 parent0.09% permutation recovery (Appendix C).

## Methods and limits

Original preprint tests, no independent code execution. No task-data collection or oracle budget is required under the exact-parent assumption; do not carry that zero-data result over to a secret from-scratch model.

## Versions and access

https://arxiv.org/pdf/2608.21615v1 . Hiding Directions Leaking Structure - Breaking ArrowCloak - Full text.
