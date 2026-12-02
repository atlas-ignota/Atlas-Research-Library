---
type: "source"
kind: "post"
title: "Supply-chain attack analysis: Ultralytics"
author: ["Larson, Seth"]
issued: "2024-12-11"
publisher: "Python Package Index Blog"
link: "https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/"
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
license: "Apache-2.0; pypi/warehouse repository LICENSE"
---
# Supply-chain attack analysis: Ultralytics

**Provenance.** Registry analysis read through official web page; helper HTTP 429. Cites William Woodruff’s original investigation, not yet read.

**Who is behind it.** PSF Security Developer-in-Residence, funded by Alpha-Omega; PyPI security role sponsored by AWS, as disclosed.

## Facts

- Four affected releases were removed: "have been removed from PyPI." (Opening; 8.3.41, 8.3.42, 8.3.45, 8.3.46; as of 2024-12-11; original reporting). ^f1

- The second malicious wave used a retained legacy credential: "an unrevoked PyPI API token" (Visibility from Attestations; as of 2024-12-11; original reporting). ^f2

- Potential platform fixes were tracking issues: "We’ve created tracking issues for both of the above changes." (How can PyPI improve?; as of 2024-12-11; original reporting). ^f3

## Views

- Larson recommends workflow audits and rotation of long-lived secrets. ^v1

## Summary

The first malicious publications used the authorized workflow/trusted publisher after build-cache compromise. A later wave used a remaining API token. Provenance distinguished those routes. PyPI proposed identifying unused tokens alongside trusted publishing and warning about mismatched environment restrictions; implementation is not established here. Precise detection, removal, revocation and last-infection clocks are absent.

## Key numbers

4 malicious versions; no victim count or exact containment duration.

## Methods and limits

Custodian analysis with attributed external forensics; trusted publishing does not secure compromised build code.
