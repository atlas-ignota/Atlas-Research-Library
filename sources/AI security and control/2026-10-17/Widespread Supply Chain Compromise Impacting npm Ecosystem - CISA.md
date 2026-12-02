---
type: "source"
kind: "report"
title: "Widespread Supply Chain Compromise Impacting npm Ecosystem"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2025-09-23"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem"
accessed: "2026-10-17"
tier: 3
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# Widespread Supply Chain Compromise Impacting npm Ecosystem

**Provenance.** Federal public alert, found through incident citations. Read the official alert directly, rather than a third-party mirror.

**Who is behind it.** USCISA issues defensive guidance and cites GitHub and original security researchers; it does not claim to have removed registry artifacts.

## Facts

- CISA’s alert is dated September 23: "September 23, 2025" (Release Date; as of 2025-09-23; original reporting). ^f1

- Its 500-plus-package total repeats incident research: "has compromised over 500 packages." (Opening, footnotei; as of 2025-09-23; repeats incident research, including [ReversingLabs](https://www.reversinglabs.com/blog/shai-hulud-worm-npm); original read this session). ^f2

- It recommends checking retained copies: "Search for cached versions of affected dependencies in artifact repositories and dependency management tools." (Recommendations; as of 2025-09-23; original reporting). ^f3

## Views

- CISA urges credential rotation, phishing-resistantMFA, dependency review and GitHub hardening. These are public recommendations, not evidence of government-led takedown or token revocation. ^v1
