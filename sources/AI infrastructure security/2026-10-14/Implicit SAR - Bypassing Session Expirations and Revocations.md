---
type: source
kind: post
title: "Implicit SAR -- Bypassing Session Expirations and Revocations"
author: ["Gerstenkorn, Ryan"]
issued: 2024-03-31
publisher: "Ryan Gerstenkorn"
link: "https://blog.ryanjarv.sh/sar/sar-4-bypassing-session-expirations-and-revocations.html"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Implicit SAR — Bypassing Session Expirations and Revocations

**Provenance.** Original AWS security research found by the parallel AWS reader. Parent read the full article and fetched its text, including the explicit updated-behavior qualification. Figures/video were represented by captions and the accompanying textual explanation; the lane did not replay the exploit.

**Who is behind it.** Self-published research by Ryan Gerstenkorn, in a technical series on self-assuming roles. The article supplies mechanisms and a narrated demonstration. No funding, sample size or independent validation is disclosed here.

## Facts

- The author's revocation-policy testing found effect "typically about six seconds later" than application (Bypassing Role Session Revocation). As of March 2024 reporting; original observation, not an AWS guarantee. ^f1
- The narrated historical demo's cutoff is 12:15:20 UTC, while a replacement session is created at "12:15:25 UTC" and escapes that cutoff (Example Demo). Same as-of date; original textual account of the example, not a measured tail series. ^f2
- Updated console behavior uses "current time plus thirty seconds" (Bypassing Role Session Revocation; Updated Revocation Behavior). Same as-of date; repeats [AWS's original revocation documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html), also read this session. ^f3

## Views

- Gerstenkorn cautions that policy delay can "take longer than 30 seconds in rare cases" (Updated Revocation Behavior). He supplies no supporting examples, population or measured rate in this article. Treat this as an expert possibility claim, not an observed maximum or measured tail probability. ^v1
- He recommends preventing role-juggling configurations rather than relying solely on detection, because legitimate AssumeRole activity can obscure a persistent chain. No numerical confidence stated. ^v2

## Summary

Temporary session expiry does not necessarily bound continued access when a principal can obtain successor sessions. The article's historical example combines a self-assuming role with a time-cutoff deny policy. Under the older console behavior, the cutoff referred to policy creation time while enforcement arrived later. A new session created in between had an issue time after the cutoff and could survive the revocation action.

The author reports roughly six seconds of delay in his tests. AWS's later future-dated cutoff mitigates that particular race, and the article explicitly warns that the old demonstration should not be read as current console behavior. Changes to implicit self-assumption further reduce affected configurations. Independent or mutually assuming roles can still require coordinated containment, because revoking only one role does not revoke other live sources of authority.

**Library interpretation:** this is a useful observation adjacent to the provider's thirty-second allowance, but its description does not define a distribution. The rare-delay caution is even less specific: it is not accompanied by trial evidence in the article. The correct library update is therefore that small experiments have measured typical delay, while the slow tail remains unquantified. The historical demonstration also measures a revocation bypass through newly issued authority, not perpetual validity of the original revoked token and not survival of a running inference process.

## Key numbers

- Typical observed policy delay ~6 seconds (^f1); no n, range or percentiles.
- Historical demo replacement minted 5 seconds after the stated cutoff (^f2).
- Updated future cutoff 30 seconds (^f3); rare exceedance is an unsupported-in-this-article assessment (^v1).

## Methods and limits

Narrative tests and a demonstration, with changed AWS behavior explicitly acknowledged. No adversarial load, regional sampling, repeated stable-denial measurement or slow-case dataset. Thirty seconds is a cutoff margin, not a certified global propagation deadline; see [[Revoke IAM role temporary security credentials - AWS]].
