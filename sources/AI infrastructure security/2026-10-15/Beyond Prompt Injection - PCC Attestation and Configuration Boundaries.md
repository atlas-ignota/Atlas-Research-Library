---
type: source
kind: post
title: "Beyond Prompt Injection: Hacking Apple's Private Cloud Compute"
author: ["Selmanaj, Drinor"]
publisher: "Sentry"
edition: "Live HTML article; exact publication date unverified"
identifier: "CVE-2026-20685"
link: "https://blog.sentry.security/beyond-prompt-injection-hacking-apples-private-cloud-compute/"
related-link: "https://security.apple.com/documentation/private-cloud-compute/releasenotes"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Beyond Prompt Injection - PCC Attestation and Configuration Boundaries.md"
---

# Beyond Prompt Injection: Hacking Apple's Private Cloud Compute

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Complete substantive article read; publication day unverified. Apple corroboration retrieved from indexed official release notes.

The importer checked facts f1 and f2 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://blog.sentry.security/beyond-prompt-injection-hacking-apples-private-cloud-compute/).

## Who is behind it
Drinor Selmanaj, Sentry researcher and rewarded discoverer, reports a first-hand vulnerability investigation. Security-vendor promotion and bounty incentives matter; production testing is expressly excluded.

## Facts
Original discoverer report for the VRE tests; the Apple release-note bullet repeats the separately named primary source retained from dot reading.

- All work used Apple’s Virtual Research Environment (VRE): "no testing was done on production infrastructure" (Disclosure). Source as of 2026-10-15 access (source undated). ^f1
- A nonce-controlled comparison used "two clean boots" and one altered boot; byte-identical bundle contents retained equivalent verifier treatment despite changed writable configuration (The attestation gap). Source as of 2026-10-15 access (source undated). ^f2
- Redirected runtime telemetry included correlated request metadata "Across three requests" (Redirecting splunkloggingd…). Source as of 2026-10-15 access (source undated). ^f3
- Selmanaj reports remediation in "5E290.3 and later" (Disclosure). Source as of 2026-10-15 access (source undated). ^f4
- Apple specifies a "privileged network position" prerequisite and "improved validation" fix (Release Notes, PCC Release 5E290.3, darwin-init). Source as of 2026-10-15 access (source undated). ^f5

## Views
The rewarded discoverer argues attestation misses behavior-changing configuration (The attestation gap; Disclosure). The comparison supports that specific boundary, not general production compromise; Sentry’s research promotion and bounty incentive matter. ^v1

## Summary
The disclosure investigates a gap between attested bundle identity and writable configuration in Apple's research environment. The clean/altered boot comparison supports a specific configuration-binding concern. Research-only access and the explicit absence of production testing bound the result. Reported remediation and Apple's separately quoted prerequisite are retained as attributed claims rather than a newly retested fix.

## Key numbers and locations
- Three-boot comparison: two clean boots and one altered boot; telemetry example spans three requests (The attestation gap; Redirecting splunkloggingd; f 2–f 3).

## Methods and limits
VRE comparison, verifier output and local telemetry capture; research-only debug access is absent in production (Proof on the VRE). No independent fix retest reported; graphics and source artifacts uninspected. No current production vulnerability established.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f2 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
