---
type: source
kind: paper
title: "Modeling the joint impact of human and AI metacognitive sensitivity on human–AI collaboration"
author: ["Li, ZhaoBin","Steyvers, Mark"]
issued: 2026-05
publisher: "Journal of Mathematical Psychology"
link: "http://dx.doi.org/10.1016/j.jmp.2026.102988"
doi: "10.1016/j.jmp.2026.102988"
accessed: 2026-10-14
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Measuring human-AI complementarity"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Modeling the joint impact of human and AI metacognitive sensitivity on human–AI collaboration

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main paper and Appendix B.1; proofs/code not audited. Peer-reviewed modeling and existing-data analysis, not a deployment trial.

## Who is behind it

UCI Department of Cognitive Sciences researchers; mathematical modeling and reanalysis rather than deployment experiment.

## Facts

- An agent can be calibrated by “always reporting 60% confidence” yet provide no case-level discrimination. Section 1.1, p2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Theorem 5.5's guarantee requires decisions to be “independent”. Section 5.2, p6. Correlated errors require a bound; perfect agreement eliminates collaboration gains. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Validation constructs “2900 human–AI dyads” from 145 people and twenty image classifiers. Section 7.2, p7. These are recombinations, not 2,900 independent participants. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Mean combined accuracy was “.826” versus .784 human-alone and .633 AI-alone. Section 7.3.2, p8. This evaluates statistical aggregation, not people following advice. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors prioritize metacognitive sensitivity alongside calibration. Useful distinction; the complementarity guarantee belongs to their signal-detection and Bayes-optimal framework, not every confidence-bearing assistant. ^v1

Analyst: reported methods estimate confidence-bin posteriors and evaluate on the same dyad observations without a described held-out split. Treat gains cautiously until out-of-sample validation. ^v2

## Summary

The paper distinguishes average confidence calibration from the ability to rank correct answers above errors. A calibrated constant confidence score can provide no useful case-level routing information. The authors derive a Bayes-optimal combination rule and express joint accuracy through metacognitive sensitivity under signal-detection assumptions. The independent-decision theorem guarantees complementarity when either agent has informative sensitivity; correlated errors change the conditions. Empirical validation recombines existing human and classifier predictions into dyads and applies statistical selection rules. This is evidence about aggregation possibilities, not people successfully following advice. The described binwise posterior estimation does not identify a held-out validation split, so measured aggregation gains require further out-of-sample confirmation before deployment expectations are drawn.

## Key numbers

- §7.3.2 p.8: combined .826, human .784, AI .633; §7.2: 2,900 recombined dyads.

## Methods and limits

- Bayes-optimal rule and distribution assumptions; no interactive deployment or described holdout.

Draft’s additional limits: Gaussian assumptions motivate the closed form; tested non-unimodal distributions show approximation errors up to seven accuracy points. No interactive LLM intervention was tested.

## Source check — 2026-10-14

- f2: verified (Theorem 5.5, §5.2 p.6). The complementarity guarantee is conditional; correlated errors require an additional bound. [Primary passage](https://mstrep.s3.amazonaws.com/publications/LiSteyvers2026.pdf).
- f3: verified (§7.2 Method p.7). Every one of 145 human participants is paired with each classifier; dyads are recombinations. [Primary passage](https://mstrep.s3.amazonaws.com/publications/LiSteyvers2026.pdf).

- Draft f1 exact quote spans 'always reporting' across PDF lines but holds. Author-hosted final PDF recovered and has CC BY 4.0 notice.

## Versions and access routes

- [Source edition / access route](https://doi.org/10.1016/j.jmp.2026.102988).
- [Source edition / access route](https://mstrep.s3.amazonaws.com/publications/LiSteyvers2026.pdf).
