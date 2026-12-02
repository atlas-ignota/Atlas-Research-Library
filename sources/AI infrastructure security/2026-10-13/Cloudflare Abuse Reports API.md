---
type: "source"
kind: "webpage"
title: "Cloudflare API: Abuse Reports — Submit an abuse report and Request review on mitigations"
author: ["Cloudflare"]
publisher: "Cloudflare Developers"
link: "https://developers.cloudflare.com/api/resources/abuse_reports/methods/create/"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Abuse reporting and provider response","Private authority and advance agreements for AI shutdown"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cloudflare Abuse Reports API

**Provenance.** Current API reference's submission chapter and [mitigation-review chapter](https://developers.cloudflare.com/api/resources/abuse_reports/subresources/mitigations/methods/review/) read; kept together as chapters of one API manual. No issued date verified.

**Who is behind it.** Provider's executable-interface documentation; authoritative schema, not evidence of operational success or legal entitlement to takedown.

## Facts

- Reporting requires entitlement; Enterprise gets it by default and "other accounts must request access"; token permission is "Trust and Safety Write" (Submit introduction). Original current reference, checked 2026-10-13. ^f1
- Phishing justification includes "the exact steps needed to view the content"; maximum 250 unique URLs with one hostname (AbusePhishing schema). Same reference, original. ^f2
- Review accepts mitigation IDs and reasons "removed" or "misclassified"; unresolved repeats are idempotent (Review, introduction/schema). Same reference, original. ^f3
- Report-level appeals are limited to "DMCA (copyright) reports." (Review introduction). Same reference, original; distinct from mitigation reviews. ^f4

## Views

- No separate recommendation or confidence claim identified in these reference chapters. ^v1

## Summary

The API supplies authenticated structured intake and machine-readable mitigation review. Phishing reports carry reporter identity/contact, precise URLs and justification; the return identifies a report. Counter-notices require additional legal attestations.

An entitled API client has authority to submit a report, not necessarily to select or command enforcement. The existence of a review endpoint helps build an audit loop but does not establish how quickly disputes are resolved.

## Key numbers

- Up to 250 same-host URLs per submission: ^f2.

## Methods and limits

Schema inspection, no live request sent. No takedown or appeal-time SLA published in these chapters; no private contract read.
