---
type: "source"
kind: "post"
title: "Our plan for a more secure npm supply chain"
author: ["René-Corail, Xavier"]
issued: "2025-09-22"
publisher: "GitHub Blog"
link: "https://github.blog/security/supply-chain-security/our-plan-for-a-more-secure-npm-supply-chain/"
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
---
# Our plan for a more secure npm supply chain

**Provenance.** Registry owner’s account of its September response and proposed reforms, found through targeted GitHub searches. Read the helper-captured article; this is the September announcement, not proof every proposed measure shipped.

**Who is behind it.** GitHub owns npm. René-Corail is its senior director of security research and leads GitHub Security Lab. This is direct evidence about the custodian’s actions, with an institutional incentive to present the response favorably.

## Facts

- GitHub dates notification of the September worm to September 14: "On September 14, 2025, we were notified of the Shai-Hulud attack" (Recent attacks; as of 2025-09-14; original reporting). ^f1

- GitHub reports removing over 500 compromised packages: "Immediate removal of 500+ compromised packages from the npm registry" (Recent attacks; as of 2025-09-22; original reporting). ^f2

- npm also prevented republication matching known indicators: "npm blocking the upload of new packages containing the malware’s IoCs (Indicators of Compromise)" (Recent attacks; as of 2025-09-22; original reporting). ^f3

- Seven-day granular tokens were part of a future roadmap: "Granular tokens which will have a limited lifetime of seven days." (npm’s roadmap; as of 2025-09-22; original reporting). ^f4

## Views

- René-Corail argues that long-lived publishing credentials and weak authentication let a single compromise propagate across maintainers; he urges trusted publishing and WebAuthn. The claim that timely action cut off replication is GitHub’s assessment, not a measured last-infection endpoint. ^v1

## Summary

GitHub describes the worm as credential theft plus autonomous republication under trusted maintainer identities. Its response combined removal of existing malicious material with indicator-based screening of subsequent uploads. These are distinct registry powers: deleting known versions cannot by itself prevent a still-authorized token publishing another version. The article provides the strongest direct custodian confirmation of the September removals, but neither an exact removal timestamp nor a token-revocation ledger. It also does not identify the original reporter.

The announced reform package comprised mandatory 2FA for local publication, replacement of classic tokens, shorter granular token lifetimes, token restrictions by default, migration from TOTP toward FIDO, and broader trusted-publishing support. These were prospective commitments. The December 9 implementation post retained a 90-day maximum for write tokens, so seven days must not be treated as a universal implemented maximum. Trusted publishing had already launched for npm in July 2025; the incident accelerated adoption rather than inventing it.

## Key numbers

500+ packages removed; notification September 14; policy announcement September 22. No exact publish-to-removal duration can be computed from this article.

## Methods and limits

First-party narrative without per-version timestamps or affected-install denominator. Compare [[npm classic tokens revoked - December 2025]] for implemented policy and [[Shai-Hulud Attack - A Persistent Secret Leaking Campaign]] for continuing September activity.
