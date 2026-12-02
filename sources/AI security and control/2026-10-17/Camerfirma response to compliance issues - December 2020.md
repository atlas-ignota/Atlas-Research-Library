---
type: "source"
kind: "webpage"
title: "Re: Summary of Camerfirma's Compliance Issues"
author: ["Muñoz, Ramiro"]
issued: "2020-12-19"
publisher: "Mozilla dev-security-policy / The Mail Archive"
link: "https://www.mail-archive.com/dev-security-policy@lists.mozilla.org/msg14014.html"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Re: Summary of Camerfirma's Compliance Issues

**Provenance.** Camerfirma's detailed public response to Mozilla's dossier, found in the distrust discussion. Read sections on subordinate supervision, revocation delays and automation. Page byline supplies author and date.

**Who is behind it.** Muñoz speaks for Camerfirma, defending its compliance programme while seeking to retain browser trust. Implementation dates are CA assertions, not independently audited outcomes in this source. No separate funding disclosure.

## Facts

- Camerfirma claimed centralized preissuance linting for MULTICERT in March 2019 and InfoCert/Intesa in April 2019 (§1, subordinate supervision): "Adoption of a centralised LINTS". Original CA statement, as of 2020-12-19. ^f1
- It claimed stronger contractual revocation rights from October 2019 and a mass revocation/substitution tool from June 2020 (§3, revocation delays): "developed and started using a massive revocation and substitution tool". Original CA implementation claim. ^f2
- Pre/post issuance cablint, x509lint and zlint were dated January 2019, automatic CAA checking June 2020 (§4, automation): "Automatic verification of CAA (June 2020)". These are CA claims of controls deployed, not evidence every profile was covered. ^f3

## Views

- The CA acknowledged that its implemented measures "were not enough to comply with the required deadlines" (§3). It blamed difficulty coordinating replacement with critical subscribers and proposed further automation. Original CA assessment; no confidence level. ^v1
- ACME for Camerfirma was planned for June 2021, alongside insourcing subordinate operations and more comprehensive audit/review (§§1/3). These were prospective commitments, not completed fixes. ^v2

## Summary

The response distinguishes controls already operating from planned changes. Its account shows a move beyond annual external audits toward centralized linting, stronger contractual authority, replacement tooling and direct control over subordinate operations. It nevertheless concedes that deployment of those measures had not achieved revocation deadlines. The proposed next steps depended partly on subscriber automation and operational insourcing rather than merely adding staff.

This is useful evidence of how a CA described adaptation under public scrutiny. It is also a testable promise record: Mozilla's dossier and subsequent decision offer separate evidence about incomplete fixes, recurrent failures and whether the plan restored confidence. The response itself cannot establish lasting effectiveness, and planned audits of all certificates should not be mistaken for an already completed census.

## Key numbers

- Claimed deployment dates: centralized subordinate linting March/April 2019; contractual rights October 2019; mass replacement tool June 2020. Planned ACME June 2021.

## Methods and limits

First-party retrospective claims and future plans, with no controlled outcome comparison or independent verification in this document.
