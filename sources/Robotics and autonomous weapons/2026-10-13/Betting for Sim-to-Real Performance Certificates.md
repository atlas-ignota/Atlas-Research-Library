---
type: "source"
kind: "paper"
title: "Betting for Sim-to-Real Performance Certificates"
author: ["Chen, Yujia", "Weng, Bowen"]
issued: 2026-08-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.21572"
doi: "10.48550/arXiv.2608.21572"
arxiv: "2608.21572"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation", "Evaluation statistics and benchmark reviews"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Betting for Sim-to-Real Performance Certificates

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read main, coverage proof and experiment appendix; remaining proofs/code unaudited. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Iowa State preprint, NIST/NSF-supported. Method proponents; statistical certificate is not regulatory approval or safety validation.

## Facts

- Algorithm 1 draws independent identically distributed real observations from P. "i.i.d." (II-A Algorithm 1 line 6). As of 2026-08-21; original. [Source checked](https://arxiv.org/html/2608.21572v1). ^f1
- Coverage is simulator-accuracy-independent within the sampling and predictable clipped-stake assumptions. "regardless of the accuracy of the simulator bank" (II-B Proposition 1 discussion). As of 2026-08-21; original. [Source checked](https://arxiv.org/html/2608.21572v1). ^f2

## Views

- Chen and Weng separate anytime coverage from interval tightness and propose simulator-bank design principles. Distinction: inaccurate simulators may reduce efficiency without defeating the conditional coverage theorem. ^v1

- Dot reader assessment: width savings aggregate methods, tasks and horizons; they are not reductions in failure risk or universally guaranteed sample savings. Command-tracking measurements occur at 50 Hz; deployment requires checking temporal dependence and stationarity against the sampling assumption. Replay mixes factorial test conditions, so the target population and sampling scheme need justification. Wealth-regret bounds are not direct interval-width guarantees. ^v2

## Summary

The paper develops a sequential performance certificate in which simulated outcomes guide bets and arriving real observations update the statistical evidence. A bank of simulators supplies candidate means and variances, with weights adjusted according to predictive performance. Before observing each real outcome, the algorithm selects a predictable, clipped stake. Inverting the resulting evidence processes produces intervals intended to cover the real performance mean simultaneously across reporting times, permitting data-dependent inspection and stopping.

The coverage result is independent of simulator accuracy within the method's assumptions. An inaccurate bank can make intervals inefficient without invalidating conditional coverage. However, the algorithm still samples independent identically distributed real observations from a specified population and operates on bounded or appropriately normalized outcomes. Validity therefore depends on the evidence-generating process, not simply on the existence of a simulation bank. The wealth-regret analysis guides simulator configuration but does not directly guarantee a particular interval width or universal reduction in sample requirements.

Experiments combine synthetic distributions, command tracking, and replayed standardized robot tests. Tracking observations and mixed test conditions require careful interpretation of dependence, stationarity, and the target population. Replayed tests need not provide matched digital twins. The contribution is a useful separation between simulator quality and statistical validity. Deployment evaluations should specify the testing envelope, sampling scheme, and measured endpoint before treating narrower certificates as evidence of reliable or safe robot performance.

## Key numbers

The sampled Facts establish the sampling assumption and coverage guarantee rather than a numerical performance estimate.

## Methods and limits

Bounded outcomes and valid real sampling; simulator quality affects efficiency, not conditional coverage. Authors separate anytime coverage from interval tightness and propose simulator-bank design principles. Distinction: inaccurate simulators may reduce efficiency without defeating the conditional coverage theorem.

Analyst: width savings aggregate methods, tasks and horizons; they are not reductions in failure risk or universally guaranteed sample savings. Command-tracking measurements occur at 50 Hz; deployment requires checking temporal dependence and stationarity against the sampling assumption. Replay mixes factorial test conditions, so the target population and sampling scheme need justification. Wealth-regret bounds are not direct interval-width guarantees.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2608.21572); checked passages are linked individually in Facts.
- The named bibliographic helper was attempted for 2608.21572 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.

## Related works

- [[Betting for Sim-to-Real Performance Evaluation]] is a distinct work: different arXiv identifiers, author sets and methods. Certificates studies conditional anytime coverage; Evaluation studies estimator efficiency and simulation-assisted evaluation. Each has its own source record.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2608.21572) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2608.21572\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Chen, Yujia","Weng, Bowen"]. Previous issued: "2026-08-21". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
