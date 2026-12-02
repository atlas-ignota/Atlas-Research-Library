---
type: "source"
kind: "post"
title: "PyPI and Shai-Hulud: Staying Secure Amid Emerging Threats"
author: ["Fiedler, Mike"]
issued: "2025-11-26"
publisher: "Python Package Index Blog"
link: "https://blog.pypi.org/posts/2025-11-26-pypi-and-shai-hulud/"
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
# PyPI and Shai-Hulud: Staying Secure Amid Emerging Threats

**Provenance.** Primary PyPI response read on the official page. The rendered blog helper returned HTTP 429; the dated maintenance addition below links the licensed repository text.

**Who is behind it.** PyPI administrator and PSF security engineer reporting his organization’s response.

## Facts

- Exposed PyPI credentials were revoked precautionarily: "We've revoked these tokens as a precaution" (Opening; as of 2025-11-26; original reporting). ^f1

- The exposed credentials still worked when reported: "were still valid." (How does this relate to PyPI?; as of 2025-11-26; original reporting). ^f2

- PyPI reports no platform exploitation: "PyPI has not been exploited" (Opening; as of 2025-11-26; original reporting). ^f3

## Views

- Fiedler recommends trusted publishing, workflow audits and human approval through GitHubEnvironments. ^v1

## Summary

A researcher disclosed long-lived PyPI secrets exposed by the npm campaign. PyPI investigated, revoked them and contacted affected users. It found no evidence of malicious use. Shared repositories publishing to both ecosystems explain the cross-registry risk. No credential count, exact report/revocation time or affected-user count is supplied.

## Key numbers

No numeric population or response duration disclosed.

## Methods and limits

Custodian report; absence of observed misuse is not proof no exposure occurred.
