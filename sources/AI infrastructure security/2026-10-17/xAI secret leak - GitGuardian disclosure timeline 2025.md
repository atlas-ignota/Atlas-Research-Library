---
type: "source"
kind: "post"
title: "xAI Secret Leak: The Story of a Disclosure"
author: ["Ferry, Gaetan"]
issued: "2025-05-07"
publisher: "GitGuardian Blog"
link: "https://blog.gitguardian.com/xai-secret-leak-disclosure/"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# xAI Secret Leak: The Story of a Disclosure

**Provenance.** Complete substantive original researcher post read in helper text. Found through contemporary xAI credential reporting. No identifier or reuse licence stated; full-text republication not made. Screenshots were not inspected or copied; no actual keys recorded.

**Who is behind it.** Ferry’s byline identifies GitGuardian security research and offensive/red-team experience. GitGuardian sells secret detection; its firsthand detection/response chronology is valuable, while criticism of xAI’s handling also markets its specialty.

## Facts

- GitGuardian’s automated scanner found an xAI key in a public repository’s .env commit “On the 2nd of March 2025” and emailed the author (Original leak and alerting). No further investigation then. Original record, May 7; exact commit/alert times absent. ^f1
- Independent rediscovery brought attention back; testing found the key still valid and able to reach public and apparently “unreleased” models, plus development/private endpoints (Independent rediscovery). Researchers then stopped investigating; no malicious use or weight theft demonstrated. Original, May 7. ^f2
- Formal notice was sent “April 30th at 11:00 AM EST”; reply came “12 hours later” and redirected the report to HackerOne (A responsible disclosure bad practice). Preserve EST as printed despite daylight-saving-season ambiguity. Original, May 7. ^f3
- A few further hours later, repository removed and “key revoked” (same section). No exact completion date/time supplied; do not label revocation April 30. This is about two months after the first alert, not a two-month security-team response after formal notice. Original, May 7. ^f4
- Caturegli’s public post predates the formal report: see [[xAI keys on GitHub - Caturegli public post April 2025]] for verified April 25 page metadata. GitGuardian’s own detailed post is May 7. ^f5

## Views

- GitGuardian explicitly says “we can only speculate” about private models’ training data (Independent rediscovery). Possible proprietary-data disclosure is an inference, not observed extraction. ^v1
- Ferry criticizes hard-to-find contacts, bug-bounty redirection and absent remediation updates; he recommends a designated response team and transparent coordination. No quantitative causal test supports those recommendations. ^v2

## Summary

A commit-author alert, organizational report and public disclosure need separate clocks. Model API access and checkpoint custody also require different evidence. The account makes no demonstrated extraction finding. The companion Krebs notes add scope estimates and a distinct July exposure.

## Key numbers

- March 2→April 25 public rediscovery: 54 calendar days; March 2→April 30 formal notice: 59 days, calculated.
- Twelve hours to reply, then a few more hours to claimed revocation (f3–f4); exact revocation timestamp absent.

## Methods and limits

Researcher self-report; no logs, independent reproduction or final xAI incident report supplied. Apparent endpoint identities do not prove what proprietary information could be recovered.
