---
type: "source"
kind: "paper"
title: "Human and Organizational Factors in Public Key Certificate Authority Failures"
author: ["Johnson, Skyler","Ferro, Katherine","Camp, L. Jean","Hadan, Hilda"]
issued: "2021-11-12"
publisher: "Proceedings of the 2021 ACM SIGSAC Conference on Computer and Communications Security"
link: "https://doi.org/10.1145/3460120.3485360"
doi: "10.1145/3460120.3485360"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Human and Organizational Factors in Public Key Certificate Authority Failures

**Provenance.** Three-page CCS paper, found by citation-following from Hadan et al. DOI verified with bib; read the [author-uploaded PDF](https://www.researchgate.net/profile/Hilda-Hadan/publication/355131643_Human_and_Organizational_Factors_in_Public_Key_Certificate_Authority_Failures/links/615f4eb5ae47db4e57a47961/Human-and-Organizational-Factors-in-Public-Key-Certificate-Authority-Failures.pdf). No library full text: p.1 grants personal/classroom copying, then says “For all other uses, contact the owner/author(s).”

**Who is behind it.** Indiana University researchers; NSF CNS1565375, Cisco and Comcast funding. This is a brief academic follow-on examining public CA reports; same research lineage as the larger journal study.

## Facts

- The methods claim "210 incidents occurred between April 2020 to April 2021" (p.2 §2.1). This is a reported-incident sample, not certificate count. Original study claim. ^f1
- Disclosure coding includes "the responsible entity or Root CA" (p.2 §2.1). This definition is broader than simply identifying whether the immediate actor self-reported. Original method. ^f2

## Views

- The authors associate CT rollout with increased discovery and disclosure, emphasizing organizational/incentive failures. The design does not identify CT's causal effect (pp.2–3). ^v1

## Summary

The study extends incident coding into a pandemic-period window. Independent coders reconciled cases, selecting a dominant cause where several existed. Its published Table 1 is materially inconsistent: displayed category rows sum to 225 incidents and 90 self reports, while the total row claims 210 and 59. PDF text extraction was readable, but a local image of the final publisher table was not obtained. The self-report split is therefore unsuitable for pooling or deriving an outsider total without checking/correcting the underlying data.

## Key numbers

- Claimed sample: 210, April 2020–April 2021 (f1); Table 1 totals conflict with rows.

## Methods and limits

Only public reports; disclosure is not necessarily first discovery. No auditor-miss denominator, consistent harm measure or causal test. Interpret quantitative results cautiously because of the table conflict.
