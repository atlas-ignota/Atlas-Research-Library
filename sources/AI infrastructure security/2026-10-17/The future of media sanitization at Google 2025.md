---
type: source
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "The future of media sanitization at Google"
author: ["Pescitelli, Paul B."]
issued: "2025-10-13"
publisher: "Google Cloud Blog"
link: "https://cloud.google.com/blog/products/identity-security/the-future-of-media-sanitization-at-google"
tier: 2
---

# The future of media sanitization at Google (2025)

**Provenance.** Read complete official blog post, found while updating [[Data deletion on Google Cloud]]. It changes the interpretation of that page's May 2024 overwrite/destruction account.

**Who is behind it.** Paul B. Pescitelli, Google's Director of Data Center Information Security. Primary operator announcement with sustainability and security marketing; no external audit opinion attached.

## Facts

- Google announced it would "start transitioning" in November 2025 from disk overwrite toward layered encryption and cryptographic erasure (opening). Announcement dated October 13, 2025; original provider plan, not evidence the fleet transition finished. ^f1
- The proposed mechanism deletes encryption keys rather than overwriting whole drives; Google claims "independent verification mechanisms" for permanent media-key deletion (Enhancing security). Original operator process claim, without naming an independent audit firm. ^f2
- Previously, devices failing erase verification were "physically destroyed"; CE is presented as allowing more hardware reuse (Sustainability). Original retrospective policy account, not a quantified destruction or breach measurement. ^f3

## Views

- Google argues storage size/complexity make overwriting unsustainable and CE improves reuse while maintaining security. The post invokes NIST and defense in depth, without providing device-level evidence or confidence intervals. ^v1

## Summary

This is an announced policy transition, not another empirical recovery study. It means an older statement that Google overwrites drives and destroys those failing verification cannot automatically be treated as its entire current process. Key custody and deletion evidence become central as physical destruction becomes less necessary.

The article does not establish completion across products or locations, expose the verification design, name an independent auditor for it, or give a sanitization failure rate. Its use of independent verification describes mechanisms; it does not by itself mean external assurance.

## Key numbers

- Announcement October 13, 2025; transition to start November 2025.
- No fleet-completion, failed-device or recovered-record count.

## Methods and limits

Provider announcement. Pair with current contractual/service scope and [[NIST SP 800-88 Rev 2 - Guidelines for media sanitization]] before evaluating a particular retirement.
