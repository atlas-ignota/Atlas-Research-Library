---
type: "source"
kind: "article"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "NIST Removes Cryptography Algorithm from Random Number Generator Recommendations"
author: ["National Institute of Standards and Technology"]
issued: "2014-04-21"
publisher: "NIST"
link: "https://www.nist.gov/news-events/news/2014/04/nist-removes-cryptography-algorithm-random-number-generator-recommendations"
---

# NIST Removes Cryptography Algorithm from Random Number Generator Recommendations

**Provenance.** Official withdrawal announcement, located through a targeted NIST search; helper HTML text checked against the article. Read the separate [final-standard catalog](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final) for the completion date.

**Who is behind it.** NIST administers the affected standards and validations. This is authoritative evidence of its actions and procurement advice, and an institutional explanation of its own failure; it does not establish who held a trapdoor key.

## Facts
- The April 21, 2014 change removed Dual EC from **draft** SP 800-90A Rev.1: "It omits an algorithm known as Dual_EC_DRBG" (opening). As of that date; original announcement, not the final standard's publication. ^f1
- NIST dates its earlier warning to September 2013, following news reports: "immediately recommended against the use of the algorithm" (fourth paragraph). Original account of its response; not the first mathematical discovery of the potential backdoor. ^f2
- Procurement advice explicitly targeted agencies and other buyers: "ask vendors if their cryptographic modules rely on Dual_EC_DRBG" (vendor-transition paragraphs). Original advice as of April 2014, not evidence that buyers complied. ^f3
- Product inclusion did not establish active use: "another approved algorithm may be used by default" (validation-list paragraph). Original qualification as of April 2014; no installed-device or intercepted-session population is supplied. ^f4

## Views
- NIST attributes removal to its evaluation and lost public confidence, and urges immediate migration rather than waiting for final revision. This is its policy judgment, without quantified risk or compliance evidence. ^v1

## Summary
NIST removed Dual EC from revised draft recommendations while retaining three alternatives and reopening comments. It told implementers to switch algorithms and buyers to ask suppliers about both inclusion and actual configuration. The announcement also records a review of the cryptographic standards process and an independent advisory review. It treats a potential weakness and public distrust as sufficient for withdrawal; it does not claim to have recovered an NSA secret or observed operational decryption.

## Key numbers
- April 21, 2014: draft removal, after September 2013 advice against use (f1–f2).
- June 24, 2015: **final** SP 800-90A Rev.1 publication, independently verified on the NIST catalog's Document History. This later date must not be folded into the 2014 announcement.

## Methods and limits
Official policy record; no empirical prevalence estimate. Compare [[Dual EC in X9.82 and SP 800-90 - NIST postmortem]] for earlier warnings and [[Practical exploitability of Dual EC in TLS]] for implementation tests.
