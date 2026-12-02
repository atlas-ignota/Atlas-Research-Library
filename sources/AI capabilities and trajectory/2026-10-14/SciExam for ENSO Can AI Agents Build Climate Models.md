---
type: source
kind: paper
title: "SciExam for ENSO: Can AI Agents Build Climate Models?"
author: ["Zhang, Yinling","Liu, Langchen","Xiu, Dongbin","Zou, Xueyan","Kuang, Xu","Wang, Mengdi","Liu, Shilong"]
issued: "2026-10-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.10513"
arxiv: "2610.10513"
license: "arXiv.org perpetual non-exclusive license"
accessed: 2026-10-15
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SciExam for ENSO: Can AI Agents Build Climate Models?

**Provenance.** Multi-university benchmark preprint, exact arXiv v1 HTML. Reading scope: Read abstract, grading setup, main comparison, simplification caveat, one-run protocol and reconstruction/forecast appendices; code/figures not inspected.

**Who is behind it.** Header lists Ohio State, Yale, UC San Diego, Stanford and Princeton. Creators evaluate their scientific benchmark and a published reference; no independent replication inspected.

## Facts

- "Each system is run once", so results describe submitted models rather than expected system performance (Appendix B.1). (Appendix B.1; as of 2026-10-07; original source). ^f1
- Forecasting is the "only test on data that the agents never saw"; reconstruction uses 1980–2014 observations supplied to agents (Appendix C.3). (Appendix C.3 and §3.3; as of 2026-10-07; original source). ^f2

## Views

- Zhang and colleagues argue independent hidden scientific tests show agents can build useful candidate ENSO models. They warn close score differences are not system rankings and same-grader model simplification gains require caution. ^v1

## Summary

SciExam tests submitted climate models using scientific criteria that are hidden from the agents during development. Its strongest held-out data distinction applies specifically to forecasting. Because each system contributes a single run, the scores characterize those produced artifacts rather than stable expected capability. The work is useful for designing more independent research evaluation, while repeated trials and external replication remain necessary for comparative system claims.

Zhang and colleagues argue independent hidden scientific tests show agents can build useful candidate ENSO models. They warn close score differences are not system rankings and same-grader model simplification gains require caution.

Library assessment based on the imported draft and sampled checks: Agents build and freeze their own diagnostics before model development; hidden graders never provide feedback. Agent observations cover 1980–2014; forecasts test 2015–2024. The reference had broader observational access but was not optimized for this composite.

Post-run simplifications are selected using the same graders, limiting validation. Year anonymization is one run of one system, not elimination of contamination. Tests leave mechanistic ambiguity. Final-checkpoint evaluation differs from agents' stated best-checkpoint objective. Replicate across seeds, scientific domains and independent tests before inferring research acceleration.

Twelve systems get six hours, build/freeze diagnostics before development, then hidden statistical/reconstruction/forecast grading. Reference was not tuned to composite and had broader observation access. Final checkpoint used despite best-checkpoint objective in prompt; grader-guided postrun simplification selects on tests.

Read abstract, grading setup, main comparison, simplification caveat, one-run protocol and reconstruction/forecast appendices; code/figures not inspected.

## Key numbers

- See Facts for the checked parameters and outcome definitions; no additional numerical claim is retained here.

## Methods and limits

Twelve systems get six hours, build/freeze diagnostics before development, then hidden statistical/reconstruction/forecast grading. Reference was not tuned to composite and had broader observation access. Final checkpoint used despite best-checkpoint objective in prompt; grader-guided postrun simplification selects on tests.

## Source check

Two quoted draft facts were checked against the primary text. Only forecasting uses unseen data; do not call all three scientific tests held out in that sense. Single runs do not establish reliable system rankings or general research acceleration.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.10513v1)
