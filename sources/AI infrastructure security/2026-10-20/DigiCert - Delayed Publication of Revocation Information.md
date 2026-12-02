---
type: "source"
kind: "report"
title: "DigiCert: delayed publication of revocation information"
author: ["Palmer, Matt","Rowley, Jeremy","Sleevi, Ryan"]
issued: "2020-05-25"
publisher: "Mozilla Bugzilla, CA Certificate Compliance"
link: "https://bugzilla.mozilla.org/show_bug.cgi?id=1640805"
edition: "Bug 1640805; description and comments through final closure"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control","Cyber and infrastructure resilience"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DigiCert: delayed publication of revocation information

**Provenance.** Imported from dot escher's DigiCert - Delayed Publication of Revocation Information.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Original Bugzilla description and selected comments 7,22,30 plus closure/status; attached measurements and images not read. Import qualifications: Normalize incident-report kind to report or webpage. Raw original HTML confirms opening2020-05-25 23:02 PDT; date is page's local date, UTC would beMay26. Retain selected-sample denominator and distinguish reported fix from measured propagation.

**Who is behind it.** Matt Palmer reports independent observations; DigiCert's Jeremy Rowley supplies operator explanations, challenged by trust-program participant Ryan Sleevi. Operator has compliance/reputation interests; no funding checked.

## Facts

- Palmer's selected history set contains 116 of 147 certificates nominally revoked within 24 hours whose effective publication missed24 hours. Exact excerpt: "116 of 147 certificates nominally revoked by DigiCert within 24 hours" (Comment7, Matt Palmer). As of May 2020 incident discussion; Independent reporter's endpoint-history analysis; dataset not independently rerun. ^f1
- DigiCert identifies a serial-number revocation path that generated responses without pushing them to origin, waiting until the next batch. Exact excerpt: "the certificate would generate an OCSP response that was not pushed to the origin server." (Comment22, Jeremy Rowley,2020/5/29 timeline entry). As of 2020-05-29; Original operator incident explanation. ^f2

## Views

- Jeremy Rowley for DigiCert: Fix the origin-publication bug and allow a distribution window within the 24 hour target. Reasoning: Response generation, origin delivery and CDN propagation are distinct stages. Confidence/limits: Operator-reported remediation; comment 30 says no end-to-end revocation-through-CDN timer yet. ^v1

## Summary

Independent reporter Matt Palmer compared recorded revocation times with publicly served OCSP responses and found that116 of 147 selected certificates nominally revoked within 24 hours still failed a strict effective-publication test. DigiCert's investigation identified a serial-number revocation bug that generated responses without pushing them to origin; the next general batch eventually published them. The discussion distinguishes database revocation, response production, delivery and endpoint observation. DigiCert later describes component monitors but acknowledges an absent end-to-end revocation-to-CDN timer. Closure records a reported fix, not independently measured universal propagation performance.

## Key numbers

- Palmer's selected history set contains 116 of 147 certificates nominally revoked within 24 hours whose effective publication missed24 hours. (Comment7, Matt Palmer).

## Methods and limits

Public CA-compliance discussion mixes independent endpoint observations and operator explanations; attached data, code and live OCSP behavior not independently tested. Selected sample is not fleet prevalence.
