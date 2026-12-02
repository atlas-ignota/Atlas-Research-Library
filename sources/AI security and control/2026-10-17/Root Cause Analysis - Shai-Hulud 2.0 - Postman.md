---
type: "source"
kind: "post"
title: "Root Cause Analysis: Shai-Hulud 2.0"
author: ["Chehab, Sam"]
issued: "2025-12-04"
publisher: "Postman Engineering Blog"
link: "https://blog.postman.com/engineering/root-cause-analysis-shai-halud-2-0/"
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
# Root Cause Analysis: Shai-Hulud 2.0

**Provenance.** Publisher’s later RCA, followed from its November 24 response. More precise timestamps differ slightly from the corrected earlier report; the RCA prose also retains an inconsistent six-hour duration.

**Who is behind it.** Postman’s security organization reporting on its own investigation and mitigation. Assertions about no customer-data impact are its conclusions.

## Facts

- Postman places its own infected automated build at November 23 21:00 PT: "2025-11-23 21:00:00 PT" (How did it happen?; as of 2025-11-24; original reporting). ^f1

- Internal anomalous-publish reports arrived November 24 00:04:55 PT: "2025-11-24 00:04:55 PT" (How did it happen?; as of 2025-11-24; original reporting). ^f2

- All tokens associated with the bot were revoked at 00:31:52 PT: "all tokens associated with that account were revoked." (How did it happen?, 00:31:52 PT; as of 2025-11-24; original reporting). ^f3

- Thirteen packages were unpublished by the owner at 02:11; npm removed the remaining four at 07:56:25 PT: "2025-11-24 07:56:25 PT: NPM Support unpublished the remaining compromised versions." (How did it happen?; as of 2025-11-24; original reporting). ^f4

- Postman says it enabled a stricter setting on all packages after the incident: "enforced the “Require two-factor authentication and disallow tokens” setting across all packages." (What we have already done; as of 2025-12-04; original reporting). ^f5

## Views

- Postman attributes its foothold to an automated build without an appropriate npm lockfile accepting compromised AsyncAPI dependencies. It distinguishes controls already implemented from planned release-age delays. ^v1

## Summary

The detailed RCA supplies the missing detection and revocation clocks. Relative to the November 23 21:00 PT infected build, internal detection at 00:04:55 PT is 3 h 04 m 55 s later; bot-token revocation at 00:31:52 is 3 h 31 m 52 s; thirteen owner removals at 02:11 are 5 h 11 m; final registry removal at 07:56:25 is 10 h 56 m 25 s. Detection to token revocation is 26 m 57 s. These calculations start from the infected build; malicious publication happened over the following fifteen minutes, so first-publish intervals may be up to fifteen minutes shorter. The earlier response post rounded final removal to 07:58 PT.

The article’s introductory claim of about six hours until final unpublication conflicts with its own detailed chronology. It also dates upstream AsyncAPI compromise to November 23 16:03:47 PT, earlier than Aikido/AsyncAPI’s reported starting clocks; no global start is inferred from these incompatible accounts. Implemented changes include restricting write access to four admins, disallowing publication tokens, enabling OIDC publishing, lockfile scanning and endpoint blocks. Minimum package age is explicitly planned rather than already enforced.

## Key numbers

17 packages ×3 versions; own infected-build clock to detection 3 h 04 m 55 s, bot-token revocation 3 h 31 m 52 s, final registry removal 10 h 56 m 25 s. These are not exact first-publish latencies.

## Methods and limits

First-party minute/second chronology; conflicting rounded narrative and differing onset definitions. No final new infection or affected downstream-install total.
