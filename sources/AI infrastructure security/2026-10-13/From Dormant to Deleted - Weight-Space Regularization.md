---
type: source
kind: paper
title: "From Dormant to Deleted: Tamper-Resistant Unlearning Through Weight-Space Regularization"
author: ["Siddiqui, Shoaib Ahmed", "Weller, Adrian", "Krueger, David", "Dziugaite, Gintare Karolina", "Mozer, Michael Curtis", "Triantafillou, Eleni"]
issued: 2025-05-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.22310"
arxiv: "2505.22310"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by-nc-sa/4.0/"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Unlearning robustness and capability recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bibliography-page-checked: 2026-10-13
bib-helper-attempted: 2026-10-14
csl-type: preprint
---

# From Dormant to Deleted: Tamper-Resistant Unlearning Through Weight-Space Regularization

**Provenance.** Primary NeurIPS 2025 work, found through unlearning citations. A reading subagent read arXiv v2, dated 2026-01-14, experiments and Appendices I-J; parent inspected the same text. Helper returned HTTP 429; page metadata pending verification.

**Who is behind it.** Cambridge/Turing, Mila and Google DeepMind researchers. Own-method evaluation in vision classifiers; funding statement not established in sections read.

## Facts

- Experiments use ResNet-18/34 on CIFAR and Imagenette, described as "small ResNet models" (section 5, Appendix J). They are not LLM experiments. Original, January 2026 version. ^f1
- Some prior methods recover near-original forget accuracy with "zero examples of the forget set" through retain-data training (abstract/section 5). Retrained controls differ. Original, same version. ^f2
- Ordinary unlearning takes about 2.5 hours, compared with nine hours for TAR, on an RTX 3090 (Appendix J). These are vision defender costs, not a frontier attack price. Original, same version. ^f3

## Views

- Siddiqui et al. argue that weight-space changes can make removal more resistant to reversal than behavioral suppression (sections 5-6). They propose regularization and connectivity diagnostics; transfer to frontier language models is untested. ^v1

## Bibliography check - fulltext lane, 2026-10-13

The supplied bib helper returned HTTP 429 from export.arxiv.org. Title, complete author list, initial submission date, identifier and license were checked against the primary arXiv page citation metadata and rights link in this session. Bibliography is page-sourced; the helper did not complete its retraction check, so retraction status remains unknown. Earlier references to pending metadata describe the prior reading pass.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2505.22310) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2505.22310, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
