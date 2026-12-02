---
type: "source"
kind: "post"
title: "Shai-Hulud — What Happened, How We Fixed It, and What We Learned"
author: ["Padhy, Ashish"]
issued: "2025-11-26"
publisher: "AsyncAPI Initiative"
link: "https://www.asyncapi.com/blog/shai-hulud-postmortem"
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
# Shai-Hulud — What Happened, How We Fixed It, and What We Learned

**Provenance.** Affected open-source project’s incident timeline, followed from Wiz’s references. Its November 24 OpenVSX removal date conflicts with Wiz’s later November 26 date; both are preserved, not reconciled without records.

**Who is behind it.** AsyncAPI Initiative’s own account, with preliminary root-cause investigation. The post explicitly does not know when or how publishing credentials were first compromised.

## Facts

- Its own incident timeline begins at 03:58:47 UTC November 24: "03:58:47 UTC — Pushing of malicious package versions to the NPM registry." (Incident Timeline; as of 2025-11-24; original reporting). ^f1

- Aikido notified the team at 10:02; token revocation began at 10:42: "10:42:00 UTC — Initial investigation and revoking of NPM tokens." (Incident Timeline; as of 2025-11-24; original reporting). ^f2

- Maintainers could deprecate but needed npm to remove versions with dependents: "unpublishing is not allowed with dependent packages." (Incident Timeline, 10:58; as of 2025-11-24; original reporting). ^f3

- npm security removed the versions at 11:46 UTC: "11:46:00 UTC — Action taken by the NPM security team to unpublish the malicious packages." (Incident Timeline; as of 2025-11-24; original reporting). ^f4

- The timeline separately records OpenVSX token revocation and registry removal: "13:45:00 UTC — Revoked OpenVSX token and reported to OpenVSX security team." (Incident Timeline; removal listed 13:52; as of 2025-11-24; original reporting). ^f5

## Views

- Padhy recommends backup maintainers able to publish and revoke credentials, scoped tokens and rotation. He reports that migration to OIDC was in progress when the attack occurred, not already completed. ^v1

## Summary

This is an unusually useful separation of maintainer and custodian authority. From its own 03:58:47 UTC publication clock, the Aikido notification at 10:02 is 6 h 03 m 13 s later; initial token revocation at 10:42 is 6 h 43 m 13 s; registry removal at 11:46 is 7 h 47 m 13 s. The 10:58 escalation to npm precedes registry removal by 48 minutes. These are calculations from stated UTC times, not a global wave timeline. Aikido’s rolling account places an earlier AsyncAPI cluster at 03:16:26; the discrepancy remains visible.

Yusuke Sugamiya reported the malicious IDE extension at 13:33, followed by OpenVSX token revocation at 13:45 and removal at 13:52—19 minutes from that report. The project timeline places this on November 24, whereas Wiz’s December 30 report dates delisting November 26 and shows installed clients persisted until a December 24 higher clean version. Neither account establishes that delisting cleaned installed extensions. Root cause remained preliminary. The report’s three-year-old npm credential and account-recovery difficulties explain its recommendations on token rotation and multiple custodians.

## Key numbers

Own npm clock: notification 6 h 03 m 13 s; revocation begins 6 h 43 m 13 s; removal 7 h 47 m 13 s; npm escalation-to-removal 48 m. OpenVSX report-to-listed-removal 19 m. No final infection timestamp.

## Methods and limits

First-party timeline, preliminary attribution, conflicts with detector onset and later OpenVSX delisting date. Its broad 24 k-repository statement is not a verified count of AsyncAPI victims.
