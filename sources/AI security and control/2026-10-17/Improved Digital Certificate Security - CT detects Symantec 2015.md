---
type: "source"
kind: "webpage"
title: "Improved Digital Certificate Security"
author: ["Somogyi, Stephan","Eijdenberg, Adam"]
issued: "2015-09-18"
publisher: "Google Security Blog"
link: "https://security.googleblog.com/2015/09/improved-digital-certificate-security.html"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Improved Digital Certificate Security

**Provenance.** Google's original notification of an unauthorized precertificate, found through the subsequent Symantec incident follow-up. Actual article text was recovered from the helper-downloaded HTML template; the helper's ordinary text file omitted it.

**Who is behind it.** Google Security/Privacy and CT product managers report a certificate for Google's own domains and describe Chrome's controls. Google is simultaneously affected party, browser operator and log operator; DigiCert operated another named log.

## Facts

- Thawte issued an unauthorized EV precertificate for google.com/www.google.com on September 14 around 19:20 GMT: "neither requested nor authorized by Google" (opening). Original affected-party account, published 2015-09-18. ^f1
- "We discovered this issuance via Certificate Transparency logs" (second paragraph), including both Google and DigiCert logs. Chrome had required EV logging since January 1, 2015. Original detection report. ^f2
- Google added its public key to revocation metadata; "the issued pre-certificate was valid only for one day" (fourth paragraph). The object is a precertificate; do not silently count it as an observed installed TLS certificate. Original response account. ^f3

## Views

- Google said it did not then have reason to believe users were at risk (closing). This is the affected browser/domain owner's assessment at publication, not proof that unauthorized issuance was harmless generally. ^v1

## Summary

This is a direct deployment example of logs exposing issuance an affected domain owner had not requested. The check did not depend on discovering the object on a live website: the precertificate appeared in independently operated CT logs because Chrome required EV logging. Google then blocked the corresponding public key and investigated with Symantec. The source establishes discovery and response in one case; it does not establish complete CT coverage, universal monitor operation or an audit false-negative rate. The later October follow-up shows the incident scope expanding beyond the initial finding.

## Key numbers

- Unauthorized precertificate: 2015-09-14 about 19:20 GMT; public notice 2015-09-18; EV logging requirement from 2015-01-01; one-day precertificate validity.

## Methods and limits

Original brief operational report. No underlying internal-alert timestamp, complete certificate population or independent measurement of time to detection.
