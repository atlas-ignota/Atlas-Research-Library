---
type: source
kind: paper
title: "Control Tax: The Price of Keeping AI in Check"
author:
  - Terekhov, Mikhail
  - Liu, Zhen Ning David
  - Gulcehre, Caglar
  - Albanie, Samuel
issued: 2025-06-05
publisher: arXiv
link: http://arxiv.org/abs/2506.05296
arxiv: "2506.05296"
accessed: 2026-11-05
license: CC BY 4.0
tier: 2
areas:
  - AI security and control
topics: ["AI monitor intervention tradeoffs and review costs"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Control Tax: The Price of Keeping AI in Check

## Provenance

Version 3 preprint supplied by dot escher. Read monitor construction, deployment assumptions, allocation definition, numerical-optimization caveat and Appendix K. The bibliography date is the first preprint date, 2025-06-05; the inspected revision is dated 2026-03-02. Reused-trajectory source (not separately read): [Kutasov et al., SHADE-Arena](https://arxiv.org/abs/2506.15740).

## Who is behind it

Mikhail Terekhov and colleagues list EPFL and MATS affiliations. They evaluate their own backdoor-generation and monitoring pipeline and then model deployment safety. Historical model prices and named versions describe that study, not current offers.

## Versions and related records

- Read source: https://arxiv.org/html/2506.05296v3 (2506.05296v3, 2026-03-02).
- arXiv record: https://arxiv.org/abs/2506.05296.

## Facts

- APPS filtering retains 2,427 problems; monitoring uses validated backdoors paired with correct solutions, creating a "balanced dataset" (§§2.1–2.2). This is selected attack evaluation, not deployment prevalence. As of version 3, 2026-03-02. Original monitor evaluation and strategic model; Appendix K reuses trajectories from Kutasov and colleagues' SHADE-Arena work, not independently read here. ^f1
- Modeled audits "perfectly identify backdoors", while attackers are "stateless" and submit independently (§3). ROC curves feed strategic safety estimates; these are not measured live rare-attack survival rates. As of version 3, 2026-03-02. Original monitor evaluation and strategic model; Appendix K reuses trajectories from Kutasov and colleagues' SHADE-Arena work, not independently read here. ^f2
- Allocation is the "expected fraction of audited samples" (§3.2), not a hard per-run ceiling. Finite-horizon and anytime analyses differ; one accepted backdoor ends the modeled game. As of version 3, 2026-03-02. Original monitor evaluation and strategic model; Appendix K reuses trajectories from Kutasov and colleagues' SHADE-Arena work, not independently read here. ^f3
- Appendix K reuses 185 Gemini2.5-Pro rollouts: 93 side-task and 92 benign. Its "translate the ROC curves" step models safety at 5% audit budget; it does not supply raw false-negative counts or execute new trajectories. As of version 3, 2026-03-02. Original monitor evaluation and strategic model; Appendix K reuses trajectories from Kutasov and colleagues' SHADE-Arena work, not independently read here. ^f4

## Views

- The authors argue that marginal modeled safety gains can require substantial monitoring cost, including in their SHADE-Arena extension (Appendix K). The conclusion depends on monitor ROC curves and strategic-model assumptions; no live survival probability is measured. ^v1

## Summary

Control Tax combines experiments on detecting inserted code backdoors with a model of repeated deployment under limited auditing resources. Filtering APPS leaves 2,427 suitable problems. Validated backdoored solutions are paired with corresponding correct solutions to form balanced evaluation sets, and monitors assign suspiciousness scores. These sets measure discrimination on selected attacks; their balance is a construction choice, not the prevalence of malicious submissions in production.

The paper then converts ROC curves into modeled safety under trusted-monitoring protocols. It assumes perfect audits and stateless, independently acting attackers. The allocation function denotes an expected fraction of audited samples over time, so it should not be read as a hard ceiling on each realized run. Numerical optimization is non-convex and may get stuck in local minima; the authors use multiple starts for their main figures.

Version 3 also analyzes 185 reused SHADE-Arena trajectories, consisting of 93 side-task and 92 benign runs, at a modeled 5% auditing budget. Thus the main-text APPS-only limitation does not describe every experiment in this revision. The extension is still a monitor re-scoring and model translation, rather than newly executed adaptive attack/deployment trajectories. Imperfect audits, coordinated attackers and distribution change remain outside the demonstrated assurance.

## Key numbers

- 2,427 retained APPS problems (§2).
- 185 reused Gemini 2.5 Pro trajectories: 93 side-task and 92 benign; modeled audit budget 5% (Appendix K).

## Methods and limits

AUC is not detection probability at a chosen operating point. Perfect auditing and stateless attacks are substantive assumptions. Main-section limitations must be read alongside Appendix K; optimizer local minima are acknowledged in Appendix J. No artifacts or raw rollout histories were inspected.
