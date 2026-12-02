---
type: "source"
kind: "report"
title: "Supervisory Guidance on Model Risk Management"
author: ["Board of Governors of the Federal Reserve System","Office of the Comptroller of the Currency"]
issued: "2011-04-04"
publisher: "Federal Reserve and Office of the Comptroller of the Currency"
link: "https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf"
report-number: "SR 11-7 attachment; OCC Bulletin 2011-12 attachment"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Financial model validation and independent challenge"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Supervisory Guidance on Model Risk Management

**Provenance.** Joint agencies' original 21-page guidance, read from the official Federal Reserve PDF, found through the assigned question and its successor. The former /supervisionreg/srletters/sr1107a1.pdf route returned 404; /boarddocs/srletters/2011/sr1107a1.pdf worked. Other version: [OCC rescinded-bulletin archive](https://www.occ.gov/static/rescinded-bulletins/bulletin-2011-12.pdf), whose attachment is the same joint work, not a second source. The former OCC attachment link returned 404. The archive has a cleaner text layer, used for the full-text transcription; its scanned bulletin wrapper was not OCRed. Superseded on 17 April 2026: [[US model risk guidance 2026 - Generative and agentic AI excluded from scope]]. Supervisory Guidance on Model Risk Management - SR 11-7 and OCC 2011-12 - Full text

**Who is behind it.** US banking supervisors setting supervisory expectations, rather than an empirical evaluation or a mandate to hire an outside audit firm. The text accommodates bank size and model materiality. Its own footnote 2 identifies earlier OCC 2000-16 and Federal Reserve guidance; 2011 is not the beginning of all bank model-validation expectations.

## Facts

- Scope includes models built by vendors: "this applies equally to models developed in-house and to those purchased from or developed by vendors or consultants" (p. 9, section V). As of 4 April 2011; original guidance. It covers input, processing and reporting components. ^f1
- The independence formulation is qualified: "Validation involves a degree of independence from model development and use" (p. 9). The default is personnel without development/use responsibility or a stake in validity; developer/user work is permitted subject to independent critical review and further validation. Same date; original expectation, not a universal external-review requirement. ^f2
- Separation of reporting lines is one means, while independence "should be judged by actions and outcomes" (p. 9). Validators should have "explicit authority to challenge developers and users and to elevate their findings" (p. 9); stature and actual changes are discussed across pp. 9–10. Same date; original governance expectations. ^f3
- Significant unresolved defects should block or tightly constrain use: "use of the model should not be allowed or should be permitted only under very tight constraints" (p. 10). Models with irreparable defects should be rejected; inability to finish validation before use should be documented with compensating controls. Same date; original expectation. ^f4
- The annual provision is a "periodic review—at least annually but more frequently if warranted" (p. 10), to decide whether the model works and validation remains sufficient. It is distinct from the full-validation interval; [[Model risk management - OCC clarification for community banks 2025]] explicitly addresses that distinction. Same date; original text. ^f5
- The three elements are "Evaluation of conceptual soundness, including developmental evidence", "Ongoing monitoring, including process verification and benchmarking", and "Outcomes analysis, including back-testing" (p. 11). Same date; original taxonomy, elaborated pp. 11–15. ^f6
- Internal audit has a separate task: "Internal audit's role is not to duplicate model risk management activities" (p. 19). It evaluates comprehensiveness, rigor and effectiveness, including validators' objectivity, competence and standing. Same date; original role allocation. ^f7
- Banks remain responsible when contracting help: "Although model risk management is an internal process, a bank may decide to engage external resources" (p. 20). An internal party should evaluate their work and track fixes; own-use validation of vendor products is discussed on p. 16. Same date; original expectations. ^f8

## Views

- The agencies identify "effective challenge" as a guiding principle and argue that incentives, competence and influence jointly determine whether it works (p. 4). They also state that skilled development and validation cannot eliminate model risk, so limits, monitoring and other information remain necessary (pp. 4–5). No numerical effectiveness estimate or confidence level is supplied. ^v1

## Summary

The guidance treats independent validation as one part of a lifecycle of development, use, governance and control. The central institutional design is effective challenge: reviewers need technical knowledge, incentives to surface problems, and enough organizational influence to change model use. Formal independence alone does not establish successful challenge. Validation is expected to examine the full model and its intended application, including vendor models, rather than just reproduce a calculation or check a development document.

The three validation elements cover conceptual soundness, continuing implementation/performance checks, and comparison with realized outcomes. Sensitivity analysis, stress testing, benchmarks and back-testing support those judgments. The text recognizes data scarcity and the difficulty of some outcome tests, but expects limitations, compensating controls and restrictions to be explicit. Material changes need validation, and periodic review should revisit whether existing validation is enough.

Governance assigns responsibilities to model owners, risk controls, senior management and internal audit. Risk controls can restrict model use and manage temporary exceptions; internal audit reviews the framework and the independence and quality of validation. Outsourcing is possible, with a bank employee responsible for evaluating and integrating the work. This is an organizational-independence precedent; it is not evidence that every review must be purchased from an external entity.

## Key numbers

- At least annual periodic model review (p. 10); three core validation elements (p. 11). Neither is a measured success rate or a validator staffing ratio.

## Methods and limits

- Normative guidance, not a survey or causal study. No headcount standard, common validation pass rate, or measured reduction in losses is supplied. The 2026 successor changes scope and phrasing; use this note for the 2011 regime and the successor note for the current text.
