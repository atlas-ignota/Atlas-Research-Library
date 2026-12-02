---
type: "source"
kind: "report"
title: "Post-Mortem / Root Cause Analysis (April 2021)"
author: ["Codecov"]
publisher: "Codecov"
link: "https://about.codecov.io/apr-2021-post-mortem/"
accessed: "2026-10-15"
license: "unknown"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
edition: "Current public postmortem; April 2021 identifies the incident, not a verified publication day"
reviewed-url: "https://about.codecov.io/apr-2021-post-mortem/"
---

# Post-Mortem / Root Cause Analysis (April 2021)

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Full postmortem read. The separately dated [security update](https://about.codecov.io/security-update/), April 15 with April 29 update, corroborates the timeline; it is not the postmortem's publication date.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://about.codecov.io/apr-2021-post-mortem/>).

## Who is behind it
Codecov reports its own incident and unnamed external forensic assistance; commercial and reputational incentives apply.

## Facts
- A customer's SHA256 "discrepancy" exposed the incident on April 1, 2021; Codecov reports immediately removing the malicious uploader change (Detection; Summary). As of 2026-10-15 reading; original source account. ^c2i1209-17-f1
- Recovery revoked the stolen distribution credential and audited and rotated "all production keys"; published container images were replaced or removed (Recovery). As of 2026-10-15 reading; original source account. ^c2i1209-17-f2
- Disclosure occurred April 15. More specific organization, repository and potentially leaked-variable notices began "from April 29th onward" (Response; Impact). As of 2026-10-15 reading; original source account. ^c2i1209-17-f3

## Methods and limits
Retrospective operator account, not a published independent audit. No affected-customer denominator, precise revocation clock or downstream rotation-completion measurement. Replacing upstream artifacts does not establish removal of cached copies.

## Views
Codecov argues that missing key-lifecycle metadata complicated rotation and prompted an internal tracking tool. That supports an inventory lesson, not demonstrated customer-wide recovery. ^c2i1209-17-v1

## Summary

Codecov’s postmortem links a malicious Bash Uploader modification to a credential extracted from an intermediate Docker layer. A customer detected a hash mismatch. Codecov describes removal of the uploader change, upstream key revocation and broad production-key rotation, followed by improved distribution practices. Downstream users still had to assess exposed environment variables and their own credentials. Incident mitigation, public disclosure and more targeted customer notification occurred on different dates.

## Key numbers

- Detected April 1 2021; public disclosure April 15 (Detection/Response).
- Targeted organization/repository/variable notices from April 29 (Impact).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Detection and Recovery. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

