---
type: "source"
kind: "post"
title: "Staying at the forefront of email security and reliability: HTTPS-only and 99.978 percent availability"
author: ["Lidzborski, Nicolas"]
issued: "2014-03-20"
publisher: "Google"
link: "https://blog.google/products-and-platforms/products/gmail/staying-at-forefront-of-email-security/"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Staying at the forefront of email security and reliability: HTTPS-only and 99.978 percent availability

**Provenance.** Read the migrated official post and legacy Gmail HTML. Same work also at https://gmail.googleblog.com/2014/03/staying-at-forefront-of-email-security.html and the Google Security Blog crosspost. The legacy helper text omits the article because it is in script/noscript blocks; the modern page contains it.

**Who is behind it.** Gmail Security Engineering Lead reporting his employer's implementation; no independent traffic audit.

## Facts
- Gmail claimed all messages were encrypted internally: "100 percent of them" (body paragraph beginning "In addition"). As of March 20, 2014; original company claim, expressly covering movement between Google's data centers. ^f1
- It attributed prioritization to "last summer’s revelations" (same paragraph). Same date; original explanation, referring to the earlier disclosure period rather than specifically dating a reaction to October's MUSCULAR story. ^f2
- HTTPS became mandatory for checking/sending Gmail: "Starting today" (body paragraph beginning "Starting today"). March 20, 2014; original rollout claim; HTTPS had already been the default since 2010. ^f3

## Views
- Google presents transport encryption as protecting message confidentiality (body paragraphs beginning "Starting today" and "In addition"); assurance claim, no residual-risk measurement. ^v1

## Summary
This is a Gmail-specific completion claim, distinct from an all-Google-traffic claim. Mandatory client HTTPS and internal message encryption are separate changes. No interconnect cipher, key custodian, or earliest completion date for every other Google service is supplied.

## Key numbers
- All Gmail messages internally encrypted: f1. The title's availability statistic is outside this review's scope.

## Methods and limits
Operator announcement, not a packet-capture test. Modern text spells out percent; legacy text uses the percent sign.
