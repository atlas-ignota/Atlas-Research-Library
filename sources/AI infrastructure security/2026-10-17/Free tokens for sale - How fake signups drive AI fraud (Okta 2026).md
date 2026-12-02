---
type: "source"
kind: "report"
title: "Free tokens for sale: How fake signups drive AI fraud"
author: ["Kirk, Jeremy","Woodyard, Mathew"]
issued: "2026-08-04"
publisher: "Okta Threat Intelligence"
link: "https://www.okta.com/blog/threat-intelligence/free_tokens_for_sale/"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Free tokens for sale: How fake signups drive AI fraud

**Provenance.** Original investigation. Found through Okta's September overview, then read the longer August report, including offers, methods and abuse-reporting outcomes. Extraction duplicates escaped HTML fragments; quotes below use rendered prose.

**Who is behind it.** Threat-intelligence directors: Kirk previously analyzed cybercrime at Intel 471; Woodyard works on identity-abuse controls. Commercial identity vendor promotes its products. Some evidence is seller advertising or probable attribution, not verified upstream telemetry.

## Facts

- Poison Claude's exposed status route reported "total_users: 881, active_users: 872" (Cheaper tokens). As of investigation published August 4, 2026; original Okta observation of operator-generated counters. Active-user window, payment status and real-person uniqueness are undefined. ^f1
- Poison Claude advertised "5-15% of the official per-token price" (Cheaper tokens). Same date; seller claim repeated by Okta, not verified equivalent inference. Claimed input: pooled AWS bonus-credit accounts. ^f2
- An AI video provider logged "over 105,000 brute force attempts to sign up" from 251 distinct IPs, June 1–July 1, 2026 (Case study). Original Okta telemetry; attempts are not successful accounts, frontier-API calls or buyers. ^f3
- After notification, Cloudflare "placed a phishing warning in front of the site" (How Okta Threat Intelligence is disrupting them). Before August 4 publication; original outcome report, not proof of upstream inference suspension. ^f4
- For another domain, as of July 16, 2026, Cloudflare "declined to take action" (same section). Original Okta report; a separate domain/date. Anthropic/AWS/Google notifications have no reported ban total or verified termination endpoint. ^f5

## Views

- Okta judges Chinese-language offerings larger than English-language cybercrime offerings, without a comparable census. Its video-signup attribution to China is probabilistic, based on VPN/email signals. ^v1
- Okta recommends signup friction, scoped/expiring credentials and session controls. Passkey claims about making bot abuse uneconomic have no cost/bypass experiment here. ^v2

## Summary

The report connects discount resale to promotions and signup fraud while distinguishing seller explanations from observations. Poison Claude and Ecomagent provision their own API credentials and route across upstream pools. Their exposed counters suggest hundreds of active users at individual services, with no audited definition or market denominator. The report does not establish every pooled account was fraudulent.

The separate video-service case provides a dated attempt series and a US$40 Tether account offer. That offer proved deceptive, so it is not a validated price for usable frontier access. Ecomagent documentation suggesting Google Vertex provenance was not reproduced in Okta's test response. These qualifications matter for claims of reliable cheap capacity.

The response evidence is concrete but narrow: notifications, a Cloudflare phishing interstitial and a dated refusal to act on another domain. None proves every access route ended, or that an interstitial blocked API requests.

## Key numbers

- 881 total/872 active: operator counters, observation day unspecified.
- Advertised 5–15% official price: not audited token equivalence.
- >105,000 signup attempts/251 IPs: video service, June 1–July 1, 2026.

## Methods and limits

Purposive sample, seller explanations, operator counters and one provider's telemetry. No global size estimate or independent durable-stop test. Source's contact with sellers/abuse desks is reported evidence; this lane made no such contact.
