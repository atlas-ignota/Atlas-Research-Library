---
type: "source"
kind: "article"
title: "DOGE Denizen Marko Elez Leaked API Key for xAI"
author: ["Krebs, Brian"]
issued: "2025-07-14"
publisher: "Krebs on Security"
link: "https://krebsonsecurity.com/2025/07/doge-denizen-marko-elez-leaked-api-key-for-xai/"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DOGE Denizen Marko Elez Leaked API Key for xAI

**Provenance.** Original publisher article body read in helper text; comments and exposure screenshots excluded from evidence. Separate from the March–May key in [[xAI secret leak - GitGuardian disclosure timeline 2025]]. No identifier shown; no actual credential recorded.

**Who is behind it.** Security reporter Brian Krebs; technical access claims attributed to researcher Philippe Caturegli and first flag to GitGuardian. Political commentary and Elez’s separately reported government access do not establish that this key reached government records.

## Facts

- Exposure: “On July 13” Elez committed agent.py containing an xAI API key to public GitHub (paragraph 3). GitGuardian first flagged it; exact detection timestamp unprovided. Original reporting as of July 14, 2025. ^f1
- Caturegli reports access to “at least 52 different LLMs” (next paragraph). This is usable credential/model access, not 52 recovered weight files or demonstrated proprietary-data theft. Original interview, July 14. ^f2
- Repository “removed shortly after” researcher notification, but the key “still works and has not yet been revoked” (paragraph beginning Mr. Elez did not respond). Original interview, July 14; removal and revocation are separate endpoints. No final revocation timestamp established in this run. ^f3
- Article published July 14, approximately one calendar day after the July 13 commit; occurrence and public reporting dates are page/body evidence (f1). No proven theft or core-system intrusion reported. ^f4

## Views

- Caturegli treats repeated key exposures as an organizational security-culture problem. This is a researcher judgment based on multiple incidents, not a measured company-wide control audit. ^v1

## Summary

The decisive distinction is between repository deletion and credential invalidation. The article does not establish government-data access, stolen weights or later closure; those require separate evidence.

## Key numbers

- At least 52 models (f2); July 13 commit→July 14 article, one calendar day (f1/f4).

## Methods and limits

Single reporter’s interviews; no final operator notice or later verified key closure located. Avoid merging this key’s unresolved endpoint with the earlier GitGuardian-reported revocation.
