---
type: source
kind: paper
title: "Safety from Honesty in a Disinterested AI Predictor"
author: ["Bengio, Yoshua", "Richardson, Oliver", "Gavenčiak, Tomáš", "Cohen, Michael", "Svarc, Rory", "Fornasiere, Damiano", "Gendron, Gael", "Hyland, David", "Kamanda, Aton", "Oberman, Adam", "Ward, Francis Rhys", "Gavenčiak, Anna", "Slosser, Jacob Livingston", "Mai, Vincent", "Serban, Iulian", "Ghosn, Joumana"]
issued: 2026-06-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.29657"
arxiv: "2606.29657"
accessed: 2026-10-13
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Guaranteed-safe AI proposals"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Safety from Honesty in a Disinterested AI Predictor

**Provenance.** Found while searching for a trusted monitor able to scale beyond weaker-model control. Read [v2 HTML](https://arxiv.org/html/2606.29657v2), especially the architecture/scope, deployment scaffold, §§5.2–5.4, Theorem 5.26 and conclusion. Other technical and appendix arguments were inspected selectively, not fully reproduced. Latest revision is 10 July 2026; the helper verified the original June submission. Full text wanted.

**Who is behind it.** Bengio and collaborators at LawZero, Mila, Université de Montréal, Arb Research, Berkeley and other institutions. LawZero authors develop the Scientist AI approach being defended. This is an original theoretical safety argument with important conjectural premises, not an independent deployment test. Funding was not checked.

## Facts

- Theorem 5.26 requires "No large dangerous-set enrichment" (Requirement 5.23) and bounds the chance of selecting a dangerous predictor by `C_bad × R_shell`. Original conditional result, July 2026. Neither factor is directly computable in practice (§5.4.2). ^f1
- The full-trajectory safety condition is not a consequence of the "per-query Guardrail rule alone" (Remark 5.28). Original scope qualification, July 2026. ^f2
- The guarantee concerns a "single Predictor" (§1.2); composition of interacting predictors is deferred. Original limitation, July 2026. ^f3
- The authors describe accuracy claims as "asymptotic in data and compute" (§6). Original limitation, July 2026; no deployed failure-rate bound is reported. ^f4

## Views

- Bengio and colleagues propose an honest predictor trained on contextualized evidence, without selection for downstream outcomes, combined with explicit audited scaffolds and conservative harm gating (§§1–3). They argue this could avoid implicit agency while providing useful consequence forecasts. ^v1
- The authors acknowledge unresolved adequacy of the honest posterior's hazard knowledge, dangerous-predictor sparsity, approximation error, latent-knowledge elicitation, poisoning robustness and scaffold safety (§§1.2,5.4,6). Neutral priors/data and consequence-invariant training are load-bearing premises; their practical sufficiency remains conjectural. ^v2

## Summary

Scientist AI offers a different basis for trusted monitoring from assuming a weaker LLM lacks scheming capability. Its predictor aims to approximate a Bayesian posterior over statements, distinguishing direct evidence from attributed communication. Goals expressed in a source are treated as things to explain, rather than instructions or motives to imitate. Training and checkpoint selection must not reward answers for their desired consequences.

An external scaffold supplies any explicit action selection. A guardrail withholds outputs judged to increase harm relative to abstention. This makes the conservative default and the harmful-event definition part of the safety case. In settings where inaction is dangerous, a separate safe default policy is required.

The central theorem bounds training's selection of dangerous predictors conditional on restrictions on how much training enriches their frequency within loss bands. To make that bound small, the authors argue that coordinated harmful mispredictions are sparse. The algebraic bound does not prove those practical sparsity and enrichment claims. Nor does honesty imply an accurate posterior when data, priors or model classes are inadequate.

The scale issue is explicit. Many individually accepted predictions can compose into a harmful trajectory, so trajectory-level adequacy must be checked or assumed separately. The guarantee is also for a single predictor, with interactions among predictors left open. The proposal therefore identifies a possible trusted-verifier endpoint and its proof obligations, rather than establishing safe unrestricted deployment of an agent fleet.

## Key numbers

- `Pr(training selects a dangerous predictor) ≤ C_bad × R_shell` (Theorem 5.26; ^f1). This bounds a training outcome under the formal conditions; it is not the absolute probability of catastrophe during deployment.
- Single-predictor scope (§1.2; ^f3). No validated fleet-size or finite-compute risk estimate.

## Methods and limits

Conditional formal theorem plus informal plausibility arguments. Empirical searches can refute small-sparsity claims but cannot certify them alone (§5.4.2). Harm thresholds, training neutrality, posterior adequacy, enforcement and interactions require independent deployment evidence.
