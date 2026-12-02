---
type: "source"
kind: "paper"
title: "Fixing HTTPS Misconfigurations at Scale: An Experiment with Security Notifications"
author: ["Zeng, Eric","Li, Frank","Stark, Emily","Porter Felt, Adrienne","Tabriz, Parisa"]
issued: 2019
link: "https://research.google/pubs/fixing-https-misconfigurations-at-scale-an-experiment-with-security-notifications/"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Abuse reporting and provider response"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fixing HTTPS Misconfigurations at Scale: An Experiment with Security Notifications

**Provenance.** Imported from dot escher's HTTPS Notifications - Read Receipts Versus Measured Repair.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** Google; University of Washington; UC Berkeley The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- The initial round was December 11, 2017, and the larger second round March 15, 2018; follow-up lasted 56 days. Eligibility and reachability constrain comparisons. Exact excerpt: "We monitored notiﬁed sites for 56 days." (§4.3 Experiment Setup, printed p.6). As reported in the edition dated 2019; Original randomized notification experiments. ^f1
- In March 2018, Search Console sent 11, 976 messages with 7, 265 reads (60.66%). WHOIS sent 14, 000 with 393 bounces (2.8%); absence of a bounce does not establish reading. Exact excerpt: "Around 60% of messages sent via Search Console were read by recipients." (§6.4 and Table6, printedp11). As reported in the edition dated 2019; Original platform logging; Table6 rows/columns visually verified. ^f2
- Search Console Cox hazard ratios, rounded, were 1.40, 1.48 and 1.35 for outdated ciphersuites, TLS and incomplete chains. These are relative hazards, not repaired fractions. Exact excerpt: "The effect size for each variable is the hazard ratio" (§4.4 Analysis, printedp6; §6.2). As reported in the edition dated 2019; Original regressions. ^f3

## Views

- Authors see modest benefits from standalone notification; contact quality, spam filters, platform incentives and browser deadlines constrain transfer to other response systems. Source authors/organization: Zeng, Eric; Li, Frank; Stark, Emily; Porter Felt, Adrienne; Tabriz, Parisa. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

Google/university researchers randomized security messages to eligible site owners and measured HTTPS configuration changes over 56 days. Search Console notifications improved remediation for several misconfigurations, while overall repair remained limited and WHOIS reachability uncertain. Read receipts are distinct from changes observed by rescanning; provider comparisons and opt-in differences are observational.

The initial round was December 11, 2017, and the larger second round March 15, 2018; follow-up lasted 56 days. Eligibility and reachability constrain comparisons. In March 2018, Search Console sent 11, 976 messages with 7, 265 reads (60.66%). WHOIS sent 14, 000 with 393 bounces (2.8%); absence of a bounce does not establish reading.

## Methods and limits

Selected original methods, results and limitations; no replication. RenderedPDFp 11 Table 6 visually checked. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://faculty.cc.gatech.edu/~frankli/papers/li-weis2019.pdf)
- [Other linked edition or publication record](https://research.google/pubs/fixing-https-misconfigurations-at-scale-an-experiment-with-security-notifications/)

## Reproduction

No copyright, All rights reserved, permission restriction or reuse licence found in authorPDF. Default freely published fulltext applies.

HTTPS Notifications - Read Receipts Versus Measured Repair - Full text
