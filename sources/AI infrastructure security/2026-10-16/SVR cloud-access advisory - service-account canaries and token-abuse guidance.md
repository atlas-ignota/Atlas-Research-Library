---
type: "source"
kind: "report"
title: "SVR Cyber Actors Adapt Tactics for Initial Cloud Access"
author: ["UK National Cyber Security Centre","Cybersecurity and Infrastructure Security Agency","International partners"]
issued: "2024-02-26"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-057a"
report-number: "AA24-057A"
accessed: "2026-10-16"
license: "UK Crown Copyright (advisory notice)"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SVR Cyber Actors Adapt Tactics for Initial Cloud Access

**Provenance.** Read the original NCSC-led joint advisory on CISA through fetch-source, particularly Service and Dormant Accounts, Cloud-Based Token Authentication, Residential Proxies and Mitigation and Detection. Alert code AA24-057A. This is detection guidance supported by undisclosed operational intelligence, not a published evaluation.

**Who is behind it.** UK NCSC with NSA, CISA, US CNMF, FBI, ASD ACSC, Canadian CCCS and New Zealand GCSB endorsing the analysis. The disclaimer says information derives from NCSC and industry sources. Underlying victim logs/sample are not disclosed; governmental threat-intelligence access is stronger than public reproducibility here.

## Facts

- The agencies report successful brute forcing/password spraying of service accounts and observed token-based victim access "without needing a password" (Access via Service and Dormant Accounts; Cloud-Based Token Authentication). As of February 26, 2024, observations concern the preceding twelve months; original joint-intelligence account with unnamed cases. ^f1
- Recommended canaries are valid-looking service accounts "never used by legitimate services"; use is described as "a high confidence signal" requiring urgent investigation (Mitigation and Detection). As of February 26, 2024; original recommended design, not a measured sensitivity or false-alarm result. ^f2

## Views

- NCSC and partners recommend combining application/host logging with other evidence because residential proxies weaken IP-based indicators. They suggest user-agent changes may be more effective than suspicious-IP searches (Residential Proxies; Mitigation and Detection), without a comparative trial, count or confidence interval. ^v1

## Detection measures and limits

No named victim detector, matched first-abuse/discovery times, labelled cohort, recall or FAR is published. Canary use has a strong logical illegitimacy signal by construction, but the advisory does not quantify attackers' probability of touching a canary or legitimate operational mistakes. It does not test rogue AI agents using genuine in-role authority.
