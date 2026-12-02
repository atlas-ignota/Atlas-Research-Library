---
type: "source"
kind: "paper"
title: "Real Money, Fake Models: Deceptive Model Claims in Shadow APIs"
author: ["Zhang, Yage","Jiang, Yukun","Chen, Zeyuan","Backes, Michael","Shen, Xinyue","Zhang, Yang"]
issued: "2026-03-02"
publisher: "arXiv"
link: "https://arxiv.org/abs/2603.01919"
arxiv: "2603.01919"
accessed: "2026-10-17"
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Real Money, Fake Models: Deceptive Model Claims in Shadow APIs

**Provenance.** Original empirical study, found through ChinaTalk's May 2026 citation. Read v3 (September 21, 2026), especially §§2–6, 8 and selected appendices, in fetched HTML and matching PDF. Initial submission date/authors verified with bib; earlier versions belong to the same arXiv record. Full text: Real Money, Fake Models - Deceptive Model Claims in Shadow APIs - Full text.

**Who is behind it.** Researchers at CISPA Helmholtz Center for Information Security and the University of Waterloo. They study provenance and reproducibility and recommend endpoint verification. Backend identity is inferred without provider ground truth. No independent replication or funding verification in this session.

## Facts

- The survey identifies "17 shadow APIs whose endpoints appear in 187 research papers" (§3.2). Metrics as of December 6, 2025; original repository/citation survey, not a customer or traffic census. Of those papers, 116 were peer-reviewed conference/journal publications. ^f1
- Infrastructure inspection found "11 are built upon open-source AI model aggregation and redistribution systems" (§3.2), primarily OneAPI/NewAPI. September–December 2025 observation window; original sample inspection, not a count of distinct upstream providers. ^f2
- Detailed experiments select "shadow APIs A, E, and H" (§4.1). As of the 2025 tests; original study of three services and eight advertised models, yielding 24 service/model endpoints. Seventeen services were not all deeply benchmarked. ^f3
- Across 24 endpoints, "45.83%" fail fingerprint verification (§5.1, PDF prose). As of 2025 tests, reported in v3; original behavioral evidence, equivalent to 11/24 tests. It does not identify every backend or establish a global fraud rate. ^f4
- Gemini-2.5-flash MedQA accuracy fell "to an average of" 36.95% from the official 83.82% (§4.2, prose). As of the 2025 tests; original comparison averaged over the three shadow services. Approximate 37% in the introduction is not every individual service's result. ^f5
- Four providers had stopped by writing, but "we do not attribute either category to our disclosure" (§6.3). As of v3 September 21, 2026; original availability observation. Two had already ceased during measurement. No developer-enforcement cause or durable upstream-access loss is established. ^f6

## Views

- Zhang and colleagues recommend treating shadow endpoints as untrusted scientific instruments: disclose endpoint/version/date, test identity repeatedly, and archive metadata (§7). Their reasoning is that access constraints create demand while opaque serving undermines reproducibility. No quantified confidence in the recommendations. ^v1

## Summary

The study measures unofficial access through research code rather than payment records. Discovery starts from ICLR/ACL 2024 papers, identifies 92 code projects using LLM APIs, and expands from endpoint URLs until no new services are found. Its definition excludes documented cloud distribution, platforms disclosing routing such as OpenRouter, and self-hosted relays using a customer's own credentials. Opaque resale and API intermediation generally are different populations.

Detailed experiments compare three popular, accessible shadow services against direct official baselines using repeated utility/safety tests, LLMmap fingerprints and distributional tests. Poor performance and inconsistent safety are broader observations than established substitution. A faithful surrogate or changed official serving can confound black-box identity tests; passing them is absence of detected substitution rather than proof of authenticity.

The evidence establishes a selected sample's existence, academic adoption, infrastructure and instability. It supplies neither global market share nor unique end-user count. The four shutdowns cannot be credited to researchers or developers: operators were not notified and cessation causes were not established.

## Key numbers

- 17 services; 187 papers; 116 peer-reviewed publications (§3.2; metrics December 6, 2025).
- Three services × eight advertised models = 24 endpoints; 11 fingerprint failures (§§4.1/5.1).
- Official MedQA 83.82%; shadow mean 36.95% for Gemini-2.5-flash (§4.2).

## Methods and limits

Academic-repository discovery favors visible research use and Chinese affiliations. The bounded September–December 2025 snapshot is not a September 2026 census. Backend details cannot be definitively recovered from behavioral checks. Numerical findings above were checked in same-edition explanatory prose rather than inferred from flattened table rows. No transaction dataset or enforcement experiment.
