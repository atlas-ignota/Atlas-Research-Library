---
type: "source"
kind: "report"
title: "Security Threat Model Review of Apple’s Child Safety Features"
author: ["Apple"]
issued: 2021-08
publisher: "Apple"
link: "https://www.apple.com/child-safety/pdf/Security_Threat_Model_Review_of_Apple_Child_Safety_Features.pdf"
archived: "https://web.archive.org/web/20210813211124/https://www.apple.com/child-safety/pdf/Security_Threat_Model_Review_of_Apple_Child_Safety_Features.pdf"
accessed: 2026-10-18
tier: 2
areas: ["AI infrastructure security"]
topics: ["Client-side content scanning and safeguards"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security Threat Model Review of Apple’s Child Safety Features

**Provenance.** Read the archived original 14-page Apple PDF, especially pp 5–6, 10, 13–14; a delegated reader read the complete document. Current Apple PDF URLs redirect to current child-safety material, so used an existing August 13, 2021 Wayback capture. The separate August 2021 technical summary is a companion explanation, not a second edition of this work. This describes a proposal that was not launched; see [[Apple response to HEAT Initiative - abandoning CSAM scanning]].

**Who is behind it.** Apple designed the proposed system and evaluated its own matching algorithm. An engineering/security argument defending its design, not an independent audit or production-outcome report. No individual byline or open licence is stated.

## Facts

- The proposed participants are Apple, iCloud Photos users, NCMEC and other unnamed child-safety organizations. A hash must be submitted independently by at least two organizations in separate sovereign jurisdictions; PSI and the encrypted "safety voucher" hide individual matches, including the count, below an account threshold (pp 5–6). August 2021; original proposed design. ^f1
- Apple tested NeuralHash against NCMEC's database using "100 million non-CSAM photographs", obtaining "3 false positives" verified by humans; a separate adult-image test of about 500,000 yielded zero (p 10). Same date; original predeployment self-test. No independent validation or live customer-error rate. ^f2
- For threshold design Apple instead assumes an image error of "one in one million", expects an initial "30 images" and targets account flagging below "one in one trillion" (p 10). Same date; conservative design assumptions and account-level claim, not observed reports or image-level precision. ^f3
- After threshold crossing, matching visual derivatives pass a second independent hash and human confirmation that they "are CSAM" before disabling/reporting the account (pp 13–14). Same date; original proposed reporting boundary, not automatic law-enforcement referral from one hash match. ^f4

## Views

- Apple argues that independent jurisdictions, global auditable code, database checks and human review reduce coercion and false-report risk (pp 6–9, 13–14). These remain conditional assurances about the architecture and institutional behaviour. ^v1

## Summary

This proposed hybrid system would perform blinded known-image matching on users' devices for iCloud Photos uploads, with server-side threshold decryption and further review. It was not a general classifier for previously unseen abuse and not surveillance of every unuploaded photo. The design withholds nonmatching images and low-count results from Apple, but intentionally reveals matching derivatives after a threshold. Apple's empirical image-matching test, conservative field assumption and intended account error bound have different denominators. None establishes a production false-report rate or confirmed-case yield.

## Key numbers

- Three matches in 100M benign photos; zero in about 500k adult images (p 10; f2).
- Assumed image error 1/M; expected 30-image threshold; intended account error below 1/trillion (p 10; f3).

## Methods and limits

Vendor threat-model analysis and predeployment tests; adversarial collision robustness, correlated errors and institutional coercion need separate scrutiny. Human review and the second hash prevent treating attacks on NeuralHash alone as demonstrated end-to-end false reports.
