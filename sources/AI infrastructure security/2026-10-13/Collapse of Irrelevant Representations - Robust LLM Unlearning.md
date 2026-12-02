---
type: source
kind: paper
title: "Collapse of Irrelevant Representations (CIR) Ensures Robust and Non-Disruptive LLM Unlearning"
author: ["Sondej, Filip", "Yang, Yushi"]
issued: 2025-09-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.11816"
arxiv: "2509.11816"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability","Unlearning robustness and capability recovery"]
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

# Collapse of Irrelevant Representations (CIR) Ensures Robust and Non-Disruptive LLM Unlearning

**Provenance.** Original selective-unlearning preprint. Read v2 dated 2025-11-13, setup/results, limitations and compute appendix directly and with a reading subagent. Helper returned HTTP 429; page metadata pending verification. Model-facing prompts and sensitive examples omitted.

**Who is behind it.** Jagiellonian/Oxford researchers. Sondej supported by Open Philanthropy; PLGrid compute acknowledged. Own-method evaluation, not independent certification.

## Facts

- Llama-3.1-8B is evaluated with a "100 epoch fine-tuning attack" on facts disjoint from evaluation (section 5). Reported development-holdout contains 112 bio and 165 cyber questions; the recovery/evaluation split is separately 80/20. Original, November 2025 version. ^f1
- CIR's reduction in post-attack accuracy is 80 times the best baseline for bio and 30 times for cyber (section 6). This is reduction magnitude, not accuracy being 80 times smaller. The limiting scale is "orders of magnitude more facts" for full-domain safety (section 8). Original, same version. ^f2
- Defender unlearning uses "251s" for bio and 201 seconds for cyber on one A100 40GB (Appendix C, Compute requirements). These exclude evaluation; Table 2 rounds both runs to five minutes including evaluation. Original, same version; not attack cost. ^f3

## Views

- Sondej and Yang argue that preserving shared representations while changing fact-specific ones improves robustness and limits disruption (sections 4, 6). They acknowledge that tendencies may need a different approach (section 8). ^v1

## Summary

CIR tries to focus unlearning updates on representations specific to the facts being removed. The authors compare it with gradient-difference and circuit-breaker baselines, controlling disruption through language-model loss. The selected proxy facts remain harder to recover under their long disjoint-fact attack.

This is useful positive evidence against treating all post-training defenses as interchangeable. There may be ways to make a narrower knowledge barrier stronger while preserving more general function. The result also highlights how small the demonstrated boundary can be: a curated fact set is not a hazardous domain, and low disruption on one text-loss metric is not full retained capability.

The relative improvement needs particular care because a large multiplier can result from a small denominator. The appropriate comparison includes the absolute remaining accuracy, original model performance, chance level, disturbance budget and attack protocol. The source's development split and the later recovery split are distinct and should not be collapsed into a single holdout count.

For EQ-2, the next uncertainty is whether selectivity survives much broader removal, independent attack tuning and access to external information. It also remains unclear how well fact-specific methods transfer to tendencies such as deceptive behavior or unsafe planning. None of these open questions negates the bounded result; they define the additional evidence needed before frontier containment can rely on it.

## Key numbers

- 8B; 100 recovery epochs; 80/20 recovery/evaluation split (section 5).
- Defender costs 251/201 A100 GPU-seconds (Appendix C/Table 2).

## Methods and limits

Curated WMDP subsets, WikiText-loss disruption control, own-method comparison and smoothed peak recovery curves. Baselines receive a larger allowed disruption budget. No frontier-scale, domain-complete or broad adaptive-attack validation.

## Bibliography check - fulltext lane, 2026-10-13

The supplied bib helper returned HTTP 429 from export.arxiv.org. Title, complete author list, initial submission date, identifier and license were checked against the primary arXiv page citation metadata and rights link in this session. Bibliography is page-sourced; the helper did not complete its retraction check, so retraction status remains unknown. Earlier references to pending metadata describe the prior reading pass.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2509.11816) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2509.11816, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
