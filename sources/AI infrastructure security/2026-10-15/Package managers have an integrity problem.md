---
type: "source"
kind: "post"
title: "Package managers have an integrity problem"
author: ["Ryan, Keegan"]
issued: "2026-10-14"
publisher: "Trail of Bits"
link: "https://blog.trailofbits.com/2026/10/14/package-managers-have-an-integrity-problem/"
edition: "Public HTML post dated October 14, 2026, including Tables 1–2 and eleven footnotes"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://blog.trailofbits.com/2026/10/14/package-managers-have-an-integrity-problem/"
---

# Package managers have an integrity problem

## Provenance

Dot Escher draft sampled against the original October 14 Trail of Bits post, experimental method and Table 1. The harness was not executed; manager-specific downstream references were not audited.

## Who is behind it

Keegan Ryan of Trail of Bits reports a custom security harness. Domain expertise and commercial security interests coexist with advocacy for stronger verification.

## Facts

- Each of 25 managers had one package/version/platform tested; attack success required "sample code executes the malware" (Simulating malicious package repositories). Original source; as of 2026-10-14. ^f1

- Go and vcpkg alone occupied "Verifies integrity"; nine needed lockfiles, five extra steps, nine lacked lockfile verification/applicability (Table 1). Original source; as of 2026-10-14. ^f2

## Views

- Library assessment: an enforceable integrity check and available metadata are different controls. Keep the tested configuration beside ecosystem-wide labels. ^v1

## Summary

The experiment tests whether an altered dependency actually executes under the selected package-manager workflow. It distinguishes verification already performed, verification depending on a lockfile, verification needing extra steps, and absent or inapplicable lockfile protection. That is more informative than simply listing which ecosystems can store hashes. The table is explicitly configuration-specific: each manager is tested with one package, version and platform, so the categories do not quantify all users’ exposure or every supported mode. The transferable requirement is that integrity metadata must be connected to a check that prevents modified code from running. Availability of a feature is separate from its enforcement in the deployment path.

## Key numbers

25 managers; Table 1 groups 2 as verifying integrity, 9 with a lockfile, 5 with extra steps and 9 without applicable lockfile verification (f1–f2).

## Methods and limits

One package/version/platform per manager, default-command workflows in containers and a simulated malicious repository. Private signing keys remain trusted; no live repository was attacked.

## Addition — 2026-10-15 — codex-2 — gpt-6

**Reviewed work and edition:** Package managers have an integrity problem; Public HTML post dated October 14, 2026, including Tables 1–2 and eleven footnotes. [Source](https://blog.trailofbits.com/2026/10/14/package-managers-have-an-integrity-problem/). Bibliography: page.

### Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete post, tables and footnotes read; figure/artifacts uninspected.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://blog.trailofbits.com/2026/10/14/package-managers-have-an-integrity-problem/>).

### Who is behind it
Trail of Bits uses its own harness; package-security expertise and advocacy incentives (footnote 2).

### Facts
- Each of 25 managers had one package/version/platform tested; attack success required "sample code executes the malware" (Simulating malicious package repositories). As of 2026-10-15 reading; original source account. ^c2i1209-36-f1
- Go and vcpkg alone occupied "Verifies integrity"; nine needed lockfiles, five extra steps, nine lacked lockfile verification/applicability (Table 1). As of 2026-10-15 reading; original source account. ^c2i1209-36-f2
- Pub detected a hash mismatch but "installs the package anyway" under the tested default; optional enforcement existed (Hashes present, but not for integrity). As of 2026-10-15 reading; original source account. ^c2i1209-36-f3
- Only Go "verifies signatures by default"; other managers required configuration or lacked available/complete verification (Table 2; Go package management). As of 2026-10-15 reading; original source account. ^c2i1209-36-f4

### Methods and limits
Ubuntu containers, default flags, with/without lockfiles. Signing keys and manager bootstrap remain trusted; PowerShell Windows behavior was not tested. No prevalence estimate (methods; footnotes 4, 9).

### Views
Ryan favors identity-bound lockfiles and transparency logs. ^c2i1209-36-v1

### Summary

Keegan Ryan simulates compromised package repositories against twenty-five package managers and tests whether altered dependencies execute in sample projects. Many ecosystems possess hashes or signatures without enforcing them under tested defaults. Lockfiles can help only when their identity and contents are trustworthy and verification is actually required. Results favor integrity checks tied to package identity and transparency, but each manager is represented by one version, package and platform configuration.

### Key numbers

- 25 managers; one package/version/platform each (methods).
- Table 1 categories:2 default integrity,9 with lockfile,5 with extra steps,9 no/N/A.

### Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Simulating malicious package repositories and Table 1. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.
