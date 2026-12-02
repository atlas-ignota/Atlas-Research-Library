---
type: "source"
kind: "paper"
title: "Conformal Prediction and Human Decision Making"
author: ["Hullman, Jessica", "Wu, Yifan", "Xie, Dawei", "Guo, Ziyang", "Gelman, Andrew"]
issued: 2025-03-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.11709"
arxiv: "2503.11709"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Conformal Prediction and Human Decision Making

## Provenance
Imported from `inbox/dot 2026-10-12/Conformal Uncertainty for Decisions - Guarantees Need a Decision Rule.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: ArXiv metadata, coverage construction and marginal-vs-conditional discussion §2.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read full main text, including assumptions, proposed behavioral strategies and research agenda; cited theorems not independently proved or replicated. CC BY 4.0, https://creativecommons.org/licenses/by/4.0/; summary and critique of https://arxiv.org/html/2503.11709v2. This is a conceptual paper, not a new human experiment.

Senior statistics/HCI researchers, several with related empirical and theoretical work. The paper deliberately challenges metric-first deployment arguments and emphasizes Bayesian decision theory. Its claim that softmax lacks probability coherence (§1) needs qualification: a softmax vector defines a normalized distribution over mutually exclusive classes even when badly calibrated; normalization alone supplies neither empirical calibration nor consistency across separately posed predictions. Do not repeat a blanket claim that softmax outputs violate probability axioms.

- Bibliographic/edition checks: Keep bib: pending; v1 2025-03-12 and v2 2025-03-18 confirmed.

## Facts
- Split conformal coverage depends on calibration and new observations being statistically exchangeable (§2). The training distribution itself need not match the calibration distribution. Distribution-free does not mean assumption-free. Exact excerpt checked: "statistically exchangeable" (§2, HTML lines 86–94). [Read source](https://arxiv.org/html/2503.11709v2). Source edition dated 2025-03-18; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- The usual guarantee is marginal coverage (§2), averaging across calibration/test draws. It does not assign the same conditional probability to every particular set, person or region of the feature space. Exact excerpt checked: "marginal coverage" (§2, HTML lines 103–108). [Read source](https://arxiv.org/html/2503.11709v2). Source edition dated 2025-03-18; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors favor evaluating uncertainty by its use in decisions, with explicit payoffs, information access and behavioral assumptions. Strong agenda-setting critique of equating a statistical coverage certificate with safe or effective human oversight; limited direct evidence for a preferred interface. Their rational and bounded-attention cases motivate experiments rather than establish deployment benefits.

Distinguish three questions: whether sets attain coverage, whether people interpret them as intended, and whether resulting actions improve outcomes under realistic costs. A minimally sized set can still omit a rare consequential possibility; a large set can preserve coverage yet be hard to use. Neither observation proves conformal methods are useless. ^v1

## Summary
A coverage guarantee becomes useful through a decision rule, information, and payoffs. The paper offers a framework for experiments rather than a demonstrated universally effective interface.

Split conformal coverage depends on calibration and new observations being statistically exchangeable (§2). The training distribution itself need not match the calibration distribution. Distribution-free does not mean assumption-free. The usual guarantee is marginal coverage (§2), averaging across calibration/test draws. It does not assign the same conditional probability to every particular set, person or region of the feature space.

Authors favor evaluating uncertainty by its use in decisions, with explicit payoffs, information access and behavioral assumptions. Strong agenda-setting critique of equating a statistical coverage certificate with safe or effective human oversight; limited direct evidence for a preferred interface. Their rational and bounded-attention cases motivate experiments rather than establish deployment benefits.

Distinguish three questions: whether sets attain coverage, whether people interpret them as intended, and whether resulting actions improve outcomes under realistic costs. A minimally sized set can still omit a rare consequential possibility; a large set can preserve coverage yet be hard to use. Neither observation proves conformal methods are useless.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records.

## Key numbers
- Split conformal coverage depends on calibration and new observations being statistically exchangeable (§2). The training distribution itself need not match the calibration distribution. Distribution-free does not mean assumption-free. (Checked fact f1.)
- The usual guarantee is marginal coverage (§2), averaging across calibration/test draws. It does not assign the same conditional probability to every particular set, person or region of the feature space. (Checked fact f2.)

## Methods and limits
- Importer reading: ArXiv metadata, coverage construction and marginal-vs-conditional discussion §2.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** A prediction set supplies no measure of relative credibility among included labels (§5). Coverage alone therefore does not specify which action minimizes expected loss. ^f3
- **Dot draft; not sampled in this import.** The paper distinguishes an oracle with joint-distribution knowledge, users checking initial beliefs against a set, users restricting candidate options, attention-constrained users and worst-case optimization (§5: possible strategies). These are candidate models, not experimentally established prevalence estimates. ^f4
- **Dot draft; not sampled in this import.** Human private signals can make model-only probabilities insufficient for the final decision (§4.1). The relevant comparator must include what the human knows and how errors are valued, rather than treating advice acceptance as success. ^f5

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2503.11709) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

