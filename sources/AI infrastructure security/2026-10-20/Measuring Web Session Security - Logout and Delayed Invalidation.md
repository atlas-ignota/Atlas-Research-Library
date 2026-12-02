---
type: "source"
kind: "paper"
title: "Measuring Web Session Security at Scale"
author: ["Calzavara, Stefano","Jonker, Hugo","Krumnow, Benjamin","Rabitti, Alvise"]
issued: "2021-12"
publisher: "Computers & Security"
link: "http://dx.doi.org/10.1016/j.cose.2021.102472"
doi: "10.1016/j.cose.2021.102472"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and session survival"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Measuring Web Session Security at Scale

**Provenance.** Imported from dot escher's Measuring Web Session Security - Logout and Delayed Invalidation.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Successful logins 6766; identifiable authentication cookies 6124; completed automatic logouts 3302. Numbers also independently stated in prose. Exact excerpt: "we only managed to automate the logout process on 3,302 sites" (§3.4.3, printed p.13). As reported in the edition dated 2021-12; Original automated measurement. ^f1
- 2601 immediately invalidated; 97 additionally within 5 min. Source prose wrongly labels 2601 as 82%, table 79%; use counts and denominator 3302 without copied wrong percentage. Exact excerpt: "we found 97 (3%) sites that did not invalidate authentication cookies immediately" (§6.1, printed p.23). As reported in the edition dated 2021-12; Original measurements. ^f2
- Prose gives 471 sessions still valid 10 days later versus table 6 unknown>10 days 469; preserve discrepancy. Exact excerpt: "471 (14%) sites also failed the third test" (§6.1, printed p.23). As reported in the edition dated 2021-12; Original measurement with inconsistent prose/table. ^f3

## Views

- Authors regard results as evidence of widespread insecure practices; do not interpret as cloud global revocation or precise latency. Source authors/organization: Calzavara, Stefano; Jonker, Hugo; Krumnow, Benjamin; Rabitti, Alvise. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

Shepherd automated login/cookie/logout testing on public websites with crowdsourced credentials. The study finds session-security weaknesses across login, cookie confidentiality, and logout. Server logout checks occurred immediately, every minute to 5 min and 10 days later. Historical selection, automated coverage and interval checks limit extrapolation to administrative revocation.

Successful logins 6766; identifiable authentication cookies 6124; completed automatic logouts 3302. Numbers also independently stated in prose. 2601 immediately invalidated; 97 additionally within 5 min. Source prose wrongly labels 2601 as 82%, table 79%; use counts and denominator 3302 without copied wrong percentage.

## Methods and limits

Selected original methods, results and limitations; no replication. Visually inspected rendered Table 6 printedp 26. Total 3302; immediate 2601(79%); within 5 min 97(3%); 5 min-10 days 135(4%); unknown>10 days 469(14%). Prose p 23 says 471; preserve discrepancy. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://www.dais.unive.it/~calzavara/papers/compsec21.pdf)
- [Other linked edition or publication record](http://dx.doi.org/10.1016/j.cose.2021.102472)
- [Other linked edition or publication record](http://hdl.handle.net/10278/5004094)

Read edition: Preprint submitted to Computers & Security.

## Reproduction

No copyright, All rights reserved, redistribution restriction or reuse licence found in fetched author preprint; default freely published fulltext applies.
