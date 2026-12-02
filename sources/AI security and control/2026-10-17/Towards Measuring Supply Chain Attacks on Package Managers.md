---
type: "source"
kind: "paper"
title: "Towards Measuring Supply Chain Attacks on Package Managers for Interpreted Languages"
author: ["Duan, Ruian","Alrawi, Omar","Kasturi, Ranjita Pai","Elder, Ryan","Saltaformaggio, Brendan","Lee, Wenke"]
issued: "2021"
publisher: "Proceedings 2021 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2021.23055"
doi: "10.14722/ndss.2021.23055"
arxiv: "2002.01139"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# Towards Measuring Supply Chain Attacks on Package Managers for Interpreted Languages

**Provenance.** Peer-reviewed NDSS study found through malware-response literature search. DOI metadata verified by helper; read conference-hosted full PDF, especially dataset outcomes and persistence definitions.

**Who is behind it.** Academic researchers, primarilyGeorgiaTech in the paper’s byline. Acknowledgements disclose ONR, NSF and an unrestrictedCisco gift; authors disclaim sponsor endorsement.

## Facts

- The investigators newly reported 339 malicious packages: "We reported these 339 new malware respectively to RMs" (§IV opening, PDF p. 8; as of 2021; original empirical report). ^f1

- 278 reported packages had been removed at the reporting cutoff: "278 (82%) have been confirmed and removed" (§IV opening, PDF p. 8; as of 2021; original empirical report). ^f2

- In the combined sample, one fifth persisted over 400 days: "20% of them persist in package managers for over 400 days" (§IV. C Persistence, PDF p. 10; as of 2021; original empirical analysis). ^f3

- Its big historic download totals do not isolate malicious versions: "both benign and malicious versions" (§IV. C Downloads, PDF p. 10; as of 2021; authors’ denominator warning). ^f4

- The authors combined 339 new samples with 312 previous reports: "combine the 339 newly-reported malware with the 312 community-reported malware" (§IV opening, PDF p. 8; as of 2021; original sample construction; 651 is their sum). ^f5

## Views

- The authors recommend ecosystem-specific package vetting, account protections and incident contingency plans. They also describe uncertain boundaries between unwanted tracking and malware that complicate registry enforcement. ^v1

## Summary

The paper introduces a comparison of npm, PyPI andRubyGems and builds the MALOSSanalysis pipeline. It reports 339 new malicious packages:7 in PyPI, 41 in npm and 291 in RubyGems. At its cutoff 278 were removed, with removal outcomes 7/7, 19/41 and 252/291 respectively. Those proportions reflect this research team’s reported set and classifications, not comparative registry-wide performance or equal response windows.

The combined 651-sample analysis reports 20%persisting more than 400 days with over 1, 000 downloads. Persistence spans discovery and response, so it cannot be treated as report-to-takedown latency. The authors explicitly warn that large event-stream/eslint-scope download totals include benign versions. Manual labeling, known-attack heuristics and verification choices can miss malware and create disagreement about what should be removed. The public conference edition supplies methods and enforcement-friction detail absent from incident headlines, but no modern 2025 registry service-level estimate.

## Key numbers

339 new reports; 278 removed(82%); 651 combined samples; 20%persistence>400 days. Registry-specific removal fractions are conditional on this sample and cutoff.

## Methods and limits

Static/dynamic/manual vetting of known/suspected malware; no randomized cross-registry comparison. Conference edition: https://www.ndss-symposium.org/wp-content/uploads/ndss2021_1B-1_23055_paper.pdf .
