---
type: "source"
kind: "paper"
title: "Explaining and Improving Information Complementarities in Multi-Agent Decision-making"
author: ["Guo, Ziyang", "Wu, Yifan", "Hartline, Jason", "Hullman, Jessica"]
issued: 2025-02-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.06152"
arxiv: "2502.06152"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Measuring human-AI complementarity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Explaining and Improving Information Complementarities in Multi-Agent Decision-making

## Provenance
Imported from `inbox/dot 2026-10-12/Information Complementarity and ILIV-SHAP - Constructed Human Experiment.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: arXiv v6 abstract metadata and primary HTML §3.1, §5 experiment design/procedure, Tables 3–5.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read main text, Appendices D–G and H empirical sensitivity; formal proofs and OSF code not audited. CC BY 4.0, https://creativecommons.org/licenses/by/4.0/. This note paraphrases and critiques https://arxiv.org/html/2502.06152v6; version matters because titles and analyses changed.

Northwestern/Microsoft Research authors evaluate their own method; no independent replication audited. The preregistration link is redacted in this version. Equation defining the posterior in §3 displays the state prior as denominator rather than signal probability, an apparent notation error. Appendix F/G also describes a Bernoulli random guess as scoring 0.75 under 1−squared-error: 0.75 instead corresponds to a fixed 0.5 probability forecast; a randomized binary guess averages 0.5. These discrepancies warrant checking the code before reusing quantitative benchmarks, not assuming the whole framework fails.

- Version 6 revised February 3, 2026; first submitted February 10, 2025. The preregistration, code and alleged equation errors were not independently audited.
- Bibliographic/edition checks: issued 2026-02-03 is v6 revision; first submitted 2025-02-10. Preserve bib: pending; ICLR publication claim not separately verified.

## Facts
- The framework measures a signal's potential incremental payoff beyond information encoded in existing decisions (§3.1: best case additional value). It does not assume actual humans achieve Bayesian optimality, nor make potential value identical to an intervention effect. Exact excerpt checked: "best case additional value" (§3.1). [Read source](https://arxiv.org/html/2502.06152v6). Source edition dated 2026-02-03; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- The online experiment has 421 US-based participants (§5), each judging twelve houses twice. Two models are crossed with three explanation interfaces. Two features are deliberately obscured as Feature X/Y to construct an information gap. Exact excerpt checked: "421 US-based participants" (§5 Participants and procedure). [Read source](https://arxiv.org/html/2502.06152v6). Source edition dated 2026-02-03; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors advocate explanations that surface information people underuse. Useful conceptual contribution with a narrow behavioral proof of concept. The tested intervention combines numerical explanation, ranking and highlighting, so benefits need not identify one unique psychological mechanism. Aggregate information value depends on the payoff, modeled signals and estimated posterior; private information or distribution change can alter it. Do not interpret estimated ceilings as universal bounds on human performance. ^v1

## Summary
Information complementarity is potential payoff beyond existing decisions. A deliberately constructed housing experiment illustrates the framework while leaving real-deployment effectiveness open.

The framework measures a signal's potential incremental payoff beyond information encoded in existing decisions (§3.1: best case additional value). It does not assume actual humans achieve Bayesian optimality, nor make potential value identical to an intervention effect. The online experiment has 421 US-based participants (§5), each judging twelve houses twice. Two models are crossed with three explanation interfaces. Two features are deliberately obscured as Feature X/Y to construct an information gap.

Authors advocate explanations that surface information people underuse. Useful conceptual contribution with a narrow behavioral proof of concept. The tested intervention combines numerical explanation, ranking and highlighting, so benefits need not identify one unique psychological mechanism. Aggregate information value depends on the payoff, modeled signals and estimated posterior; private information or distribution change can alter it. Do not interpret estimated ceilings as universal bounds on human performance.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records.

## Key numbers
- The framework measures a signal's potential incremental payoff beyond information encoded in existing decisions (§3.1: best case additional value). It does not assume actual humans achieve Bayesian optimality, nor make potential value identical to an intervention effect. (Checked fact f1.)
- The online experiment has 421 US-based participants (§5), each judging twelve houses twice. Two models are crossed with three explanation interfaces. Two features are deliberately obscured as Feature X/Y to construct an information gap. (Checked fact f2.)

## Methods and limits
- Importer reading: arXiv v6 abstract metadata and primary HTML §3.1, §5 experiment design/procedure, Tables 3–5.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Models have similar standalone errors but different complementary information. The high-complementarity model with augmented explanations reduces absolute percentage error by 6.94 percentage points versus 5.88 with ordinary SHAP (§5: 6.94%; Table 3). This is improvement relative to initial judgments, not 6.94% relative accuracy growth. ^f3
- **Dot draft; not sampled in this import.** The overall model contrast is nonsignificant in the authors' corrected test (Appendix D, Table 4: 0.555), despite the prose saying the higher-complementarity model gives greater improvements. Explanation-specific results and the overall model comparison must remain separate. ^f4
- **Dot draft; not sampled in this import.** Table 5 distinguishes Participants from Observations (N): 421 people contribute 5,052 judgments. Appendix D's Welch tests reference observation counts; dependence within people requires scrutiny. The main Bayesian model separately includes participant effects. ^f5
- **Dot draft; not sampled in this import.** The authors explicitly call the experiment complementarity by construction and request real-deployment work (§7). Radiology and deepfake demonstrations are retrospective information analyses, not prospective deployment trials. ^f6

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2502.06152) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2502.06152\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Guo, Ziyang","Wu, Yifan","Hartline, Jason","Hullman, Jessica"]. Previous issued: "2025-02-10". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
