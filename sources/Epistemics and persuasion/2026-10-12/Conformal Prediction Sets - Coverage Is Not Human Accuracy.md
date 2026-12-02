---
type: "source"
kind: "paper"
title: "Evaluating the Utility of Conformal Prediction Sets for AI-Advised Image Labeling"
author: ["Zhang, Dongping", "Chatzimparmpas, Angelos", "Kamali, Negar", "Hullman, Jessica"]
issued: 2024-05-11
publisher: "Proceedings of the CHI Conference on Human Factors in Computing Systems"
link: "http://dx.doi.org/10.1145/3613904.3642446"
doi: "10.1145/3613904.3642446"
arxiv: "2401.08876v3"
accessed: 2026-10-12
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://creativecommons.org/licenses/by/4.0/"
csl-type: proceedings-article
oa-url: "https://doi.org/10.1145/3613904.3642446"
oa-version: "publishedVersion"
---

# Evaluating the Utility of Conformal Prediction Sets for AI-Advised Image Labeling

## Provenance
Imported from `inbox/dot 2026-10-12/Conformal Prediction Sets - Coverage Is Not Human Accuracy.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Version metadata, §2.1 coverage, image corruption §3.2.3 and §4.1 sample.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read main design, results and limitations; supplements/code unaudited. Peer-reviewed Northwestern HCI study. Authors favor useful uncertainty communication but report negative results. Selected images, one classifier and US Prolific users limit transfer.

- Bibliographic/edition checks: Keep bib: pending; v3 date 2024-02-18 confirmed; later arXiv versions exist through v7 dated 2024-04-25. Distinguish version read v3 from subsequent accepted/published version; DOI is draft-listed and not bibliographically verified.

## Facts
- 599 valid responses remained (§4.1), each labeling sixteen images across four randomized display conditions (§3). Exact excerpt checked: "599 valid responses" (§4.1, HTML line 295). [Read source](https://arxiv.org/html/2401.08876v3). Source edition dated 2024-02-18; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Coverage is marginal (averaged) (§2.1), not a guarantee of human accuracy. Exchangeability fails for corrupted images (§3.2.3); observed coverage under selected corruptions does not guarantee arbitrary-shift robustness. Exact excerpt checked: "marginal (averaged)" (§2.1, HTML line 109; §3.2.3 lines 168–169). [Read source](https://arxiv.org/html/2401.08876v3). Source edition dated 2024-02-18; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Useful behavioral evidence that uncertainty interfaces need outcome tests. Set-size comparisons cross different images, so cognitive-load explanations are not isolated causal effects. Willingness-to-pay is hypothetical and cannot identify each person's counterfactual benefit. Do not extrapolate synthetic-corruption results to adversarial robustness or operational safety. ^v1

## Summary
Conformal coverage and human labeling accuracy answer different questions. Selected corruption tests demonstrate why statistical certificates still need behavioral and distribution-shift evaluation.

599 valid responses remained (§4.1), each labeling sixteen images across four randomized display conditions (§3). Coverage is marginal (averaged) (§2.1), not a guarantee of human accuracy. Exchangeability fails for corrupted images (§3.2.3); observed coverage under selected corruptions does not guarantee arbitrary-shift robustness.

Useful behavioral evidence that uncertainty interfaces need outcome tests. Set-size comparisons cross different images, so cognitive-load explanations are not isolated causal effects. Willingness-to-pay is hypothetical and cannot identify each person's counterfactual benefit. Do not extrapolate synthetic-corruption results to adversarial robustness or operational safety.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- 599 valid responses remained (§4.1), each labeling sixteen images across four randomized display conditions (§3). (Checked fact f1.)
- Coverage is marginal (averaged) (§2.1), not a guarantee of human accuracy. Exchangeability fails for corrupted images (§3.2.3); observed coverage under selected corruptions does not guarantee arbitrary-shift robustness. (Checked fact f2.)

## Methods and limits
- Importer reading: Version metadata, §2.1 coverage, image corruption §3.2.3 and §4.1 sample.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** For hard shifted images with larger sets, accuracy was 51.1% with conformal sets versus 52.2% without advice (§4.2.3: almost identical); intervals overlap. Superiority to Top-k advice need not mean improvement over unaided users. ^f3
- **Dot draft; not sampled in this import.** Authors acknowledge untested post-hoc calibrated softmax comparators (§5.1). Display layout, confidence values and candidate count also differ (§3.3.1). ^f4

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2401.08876v3](https://arxiv.org/pdf/2401.08876v3). The library does not contain a new complete reproduction from this pass.

