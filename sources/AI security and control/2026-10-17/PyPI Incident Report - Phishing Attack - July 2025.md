---
type: "source"
kind: "post"
title: "Incident Report: Phishing Attack"
author: ["Fiedler, Mike"]
issued: "2025-07-31"
publisher: "Python Package Index Blog"
link: "https://blog.pypi.org/posts/2025-07-31-incident-report-phishing-attack/"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "Apache-2.0; pypi/warehouse repository LICENSE"
---
# Incident Report: Phishing Attack

**Provenance.** Registry incident report read through the official web page. The rendered blog helper returned HTTP 429; the dated maintenance addition below records recovery from the official repository. The original summary was limited by browser reproduction limits; the later repository recovery supplies a licensed full text.

**Who is behind it.** Responding PyPI administrator/PSF Safety and Security Engineer; firsthand custodian account.

## Facts

- Four accounts were phished: "4 user accounts" (Summary; as of 2025-07-31; original reporting). ^f1

- Attackers generated two subsequently revoked credentials: "2 API Tokens" (Summary; as of 2025-07-31; original reporting). ^f2

- The owner confirmed first removal July 28 at 16:38 UTC: "confirming removal of 0.5.15" (Timeline; as of 2025-07-28; original reporting). ^f3

- At 16:54 UTC the owner confirmed the second removal and token deletion: "0.5.16 as well as suspicious API Token" (Timeline; as of 2025-07-28; original reporting). ^f4

## Views

- Fiedler favors WebAuthn over phishable TOTP and describes registrar/CDN coordination. ^v1

## Summary

An unnamed threat hunter reported num2words 0.5.15 at 15:59 UTC. Owner-confirmed removals followed 39 and 55 minutes later; exact deletion and first-publication times are absent. The owner removed both releases and the suspicious token. PyPI investigated accounts; NameSilo disabled the phishing domain at 16:20 UTC. No infected-download count or final infection is given.

## Key numbers

4 accounts; 2 tokens; 2 releases. 39/55 minutes are report-to-confirmation intervals.

## Methods and limits

First-party timeline; confirmations bound actions rather than timestamping them exactly.
