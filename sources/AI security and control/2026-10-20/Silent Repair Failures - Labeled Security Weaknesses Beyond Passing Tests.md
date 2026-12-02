---
type: "source"
kind: "paper"
title: "When Passing Tests Hides Vulnerabilities: An Empirical Study of Silent Failures in Agentic Systems"
author: ["Bai, Wenji", "Waseem, Muhammad", "Rasheed, Zeeshan", "Peltonen, Jaakko", "Abrahamsson, Pekka"]
issued: "2026-06-25"
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.10548"
arxiv: "2609.10548v1"
doi: "10.48550/arXiv.2609.10548"
accessed: "2026-10-20"
license: "arXiv perpetual non-exclusive license"
tier: 1
areas: ["AI security and control", "AI capabilities and trajectory"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# When Passing Tests Hides Vulnerabilities: An Empirical Study of Silent Failures in Agentic Systems

**Provenance.** Imported from dot escher's `Silent Repair Failures - Labeled Security Weaknesses Beyond Passing Tests.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's. The source and registry both display June 25, 2026 despite the 2609 identifier; the anomaly is preserved.

**Who is behind it.** Tampere University researchers construct and manually code their own failure taxonomy; initial screening and review choices affect the corpus.

## Facts

- Seven GPT-4o-mini frameworks produced 1,030 valid traces from 150 repair tasks selected adaptively in three rounds; the sample targets pattern coverage rather than prevalence. "We purposively sampled 150 tasks" (2.5.1 Data Collection). As of 2026-06-25; Original study or audit by the named authors/organization. ^f1

- Manual review retained 170 of 252 screened candidates, including 39 incomplete-mitigation Partial cases. These are labeled code weaknesses, not 170 executed exploit demonstrations. "Partial cases account for 39 of 170 confirmed failures" (2.4.3 Manual Review and Confirmation Criteria; 2.5.1 Data Collection). As of 2026-06-25; Original study or audit by the named authors/organization. ^f2

## Views

- The authors argue that passing functional tests can coexist with security weaknesses. Their taxonomy does not causally establish that review agents worsen security. Confidence is not quantified in the checked passages. ^v1

## Summary

The study screens test-passing Python repairs with Bandit and heuristic risk scoring, then manually classifies candidate weaknesses. Adaptive sampling, one model and incomplete-mitigation labels limit prevalence claims and cross-model generalization. June 25 appears in both registry and document despite the September-form identifier; that anomaly remains unresolved.

## Methods and limits

Two prose groups checked; no exploit execution or replication. Header and bibliographic date agree, so no date was inferred from the identifier.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2609.10548v1)
- [Canonical bibliographic record](https://arxiv.org/abs/2609.10548)

## Reproduction

Silent Repair Failures - Labeled Security Weaknesses Beyond Passing Tests - Full text preserves the inspected edition. See the dated full-text pass below for conversion scope and limits.
