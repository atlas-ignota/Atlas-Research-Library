---
type: source
kind: webpage
title: "FIRST.Org REST API: GET /teams"
author: ["Forum of Incident Response and Security Teams"]
publisher: "FIRST"
link: "https://api.first.org/v1/get-teams"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# FIRST Teams API

**Provenance.** FIRST's primary documentation for its team directory API. Read its scope, filters and example schema.

**Who is behind it.** FIRST is the incident-response membership organization maintaining this directory. Directory membership and public fields are not independent tests of response performance.

## Facts

- The documented endpoint is https://api.first.org/data/v1/teams; country filtering uses "ISO 2-letter code" (Additional Parameters). As of access; original documentation. ^f1
- The example schema includes team, host organization, email, phone, emergency phone, hours, timezone and "constituency-description" (Response). As of access; original schema example, whose sample records date from 2016, not a current team census. ^f2
- The members scope is "Only available to authenticated Team Members" (Scope); public and PGP scopes are separately documented. As of access; original access rules. ^f3

## Views

- No measured universal coverage, emergency acknowledgment rate or intervention authority is stated.
