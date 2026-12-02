---
type: "source"
kind: "post"
title: "Security issue: compromised npm packages of ua-parser-js (0.7.29, 0.8.0, 1.0.0) - Questions about deprecated npm package ua-parser-js"
author: ["SuperOleg39","Salman, Faisal","ua-parser-js issue participants"]
issued: "2021-10-22"
publisher: "GitHub, faisalman/ua-parser-js issue 536"
link: "https://github.com/faisalman/ua-parser-js/issues/536"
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
license: "MIT; repository licence and GitHub Terms D.6; original-era licence included"
---
# Security issue: compromised npm packages of ua-parser-js (0.7.29, 0.8.0, 1.0.0) - Questions about deprecated npm package ua-parser-js

**Provenance.** Original incident discussion and npm metadata, read from public API snapshots saved in the run folder. Issue comments are individually timestamped; a web-page 404 observation is a user report, not registry audit telemetry.

**Who is behind it.** The maintainer describes his own account takeover; other participants are community observers. Identity, authority and exact observation surfaces vary by comment.

## Facts

- npm metadata records the first malicious publish at 12:15:21.378 UTC: "2021-10-22T12:15:21.378Z" (registry.npmjs.org/ua-parser-js, time[0.7.29]; as of 2021-10-22; original npm metadata, retrieved 2026-10-17). ^f1

- The public issue already reproduced a registry hijack warning by 13:46:48 UTC: "This package has been hijacked. Please revert to 0.7.28" (Issue body, API created_at 2021-10-22 T 13:46:48 Z; as of 2021-10-22; original reporting). ^f2

- At 15:38:07 the maintainer could deprecate but could not unpublish: "I can only deprecate them with a warning message." (Salman comment 949742904; as of 2021-10-22; original reporting). ^f3

- A community user still saw the malicious versions at 21:24:18 UTC: "the malicious versions are still published on NPM" (esryanoakley comment 949967759; as of 2021-10-22; original reporting). ^f4

- Another user reported removal by 21:39:30 UTC: "pages for them return 404s" (AnttiMK comment 949974335; as of 2021-10-22; original reporting). ^f5

- The first superseding clean release came at 16:16:08.807 UTC: "2021-10-22T16:16:08.807Z" (registry.npmjs.org/ua-parser-js, time[0.7.30]; as of 2021-10-22; original npm metadata, retrieved 2026-10-17). ^f6

## Views

- Salman believes his npm account was hijacked, describes distracting email spam and asks npm support to unpublish. An observer’s lack-of-2FA inference is not treated here as an established forensic finding. ^v1

## Summary

The three malicious versions were 0.7.29, 0.8.0 and 1.0.0, published within about a minute at 12:15–12:16 UTC. Clean replacements 0.7.30, 0.8.1 and 1.0.1 followed 16:16:08.807, 16:23:53.062 and 16:26:19.004 UTC. The first replacement was 4 h 00 m 47.429 s after first malicious publication. This is the origin of an approximately four-hour mitigation window; it does not establish removal.

The issue’s creation places an upper bound of 1 h 31 m 26.622 s on public detection/deprecation. Community comments instead bound apparent registry removal between 21:24:18 and 21:39:30 UTC, or 9 h 08 m 56.622 s to 9 h 24 m 08.622 s after onset, assuming their observations describe availability accurately. One comment checks a package page rather than a tarball fetch; therefore this is a reported removal bound, not a verified serving-log interval. No defensive token-revocation time, actual malicious-download total or final infection time was located.

## Key numbers

First publish 12:15:21.378 UTC; public warning by 13:46:48; first clean release 16:16:08.807; reported removal between 21:24:18 and 21:39:30. All October 22 UTC.

## Methods and limits

Primary npm time fields plus original timestamped comments. Selected snapshots are not a full discussion reproduction; full-text wanted. Original advisory: https://github.com/advisories/GHSA-pjwm-rvh2-c87w . Original [npm metadata](https://registry.npmjs.org/ua-parser-js).
