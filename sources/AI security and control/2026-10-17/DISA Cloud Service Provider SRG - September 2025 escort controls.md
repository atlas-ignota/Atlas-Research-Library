---
type: source
kind: standard
title: "Cloud Service Provider Security Requirements Guide, Version 1, Release 5"
author: ["Defense Information Systems Agency"]
issued: 2025-09-03
publisher: "DISA"
link: "https://s3.documentcloud.org/documents/26103321/srg-9-25.pdf"
report-number: "Version 1, Release 5; 03 September 2025"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Insider controls in nuclear and classified programmes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cloud Service Provider Security Requirements Guide, Version 1, Release 5

**Provenance.** Government requirements document linked by ProPublica's September 19 follow-up. DocumentCloud landing page returned 403; its public S3 PDF worked. Cover, personnel context and §5.17 checked directly. DISA Cloud Service Provider SRG - September 2025 escort controls - Full text.

**Who is behind it.** DISA setting requirements for defense cloud providers. The archival copy is press-hosted; it is a dated instrument rather than proof of compliance or the latest 2026 edition.

## Facts
- Escorts must be "technically qualified in the code/system or technology" (§5.17.2, printed p.95). As of September 3, 2025; original requirement. ^f1
- Permitted view-only infrastructure access for personnel from non-adversarial countries requires a process "approved in writing by the Authorizing Official" (§5.17.3, p.95). Other access is prohibited for provisionally authorized environments at IL4 or higher. Original rule, subject to its stated scope. ^f2
- "All logs must be made available" to the annual third-party assessor and on request to the authorizing official (§5.17, p.95). Required content includes escort identities/country, command results and changed settings. Original requirement. ^f3

## Views
- DISA treats technical comprehension, prior authorization and retained maintenance evidence as necessary safeguards. This is an implied control rationale, not a measured effectiveness claim. ^v1

## Summary
The new remote-maintenance section specifies testable obligations rather than a generic promise of qualified supervision. It prohibits proxy access that evades personnel rules, permits a bounded view-only route, and makes maintenance logs reviewable by designated assessors.

## Key numbers
- Section 5.17, printed p.95; IL4-or-higher access restriction (f2).

## Methods and limits
No before/after redline or actual vendor logs were inspected. The text establishes what this edition requires, not what Microsoft deployed. Do not substitute it for the June 2026 V1R7 edition or presume every foreign worker is prohibited under this historical rule.
