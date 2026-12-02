---
type: "source"
kind: "post"
title: "(RESOLVED) Version 4.4.2 published to npm is compromised"
author: ["Informatic","Junon, Josh (Qix)"]
issued: "2025-09-08"
publisher: "GitHub, debug-js/debug issue1005"
link: "https://github.com/debug-js/debug/issues/1005"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "MIT; repository licence and GitHub Terms D.6; original-era licence included"
---
# (RESOLVED) Version 4.4.2 published to npm is compromised

**Provenance.** Original issue and Qix’s timestamped incident updates, read from GitHub API snapshots. The main comment was edited through September 15; a separate unedited September 8 comment confirms the removal-message timestamp.

**Who is behind it.** Compromised maintainer Qix provides firsthand recovery experience and relays npm support messages. npm’s underlying private support ticket was not read.

## Facts

- By 19:59:55 UTC Qix relayed npm’s confirmation of removal: "All impacted package versions have been taken down." (Qix comment 3267751825, API created_at 2025-09-08 T 19:59:55 Z; as of 2025-09-08; npm statement relayed by affected maintainer). ^f1

- Account restoration is separately recorded at 23:48 CEST, 21:48 UTC: "My account has been restored" (Qix main comment 3266868187, update 08 Sep 23:48 CEST; as of 2025-09-08; original reporting). ^f2

- Another maintainer had already replaced Chalk releases while Qix was locked out: "has already published over anything under @chalk and has booted me off." (Qix update 08 Sep 17:35 CEST; as of 2025-09-08; original reporting). ^f3

- New patch releases days later targeted retained mirror copies: "to help cache-bust some of you on e.g. private registries or mirrors." (Qix update 11 Sep 22:50 CEST; as of 2025-09-11; original reporting). ^f4

## Views

- Qix explicitly tells users that absence of a bad version number is insufficient evidence of safety until npm confirms status. His account illustrates limited maintainer visibility into the registry’s response. ^v1

## Summary

Using first listed publication 13:12:10.343 UTC and the separate 19:59:55 UTC support-message comment, complete removal is confirmed by 6 h 47 m 44.657 s after onset, not at an exact deletion instant. Restoration at 21:48 UTC is a different recovery milestone, about 8 h 36 m later. Sindre Sorhus’s replacement of Chalk releases was an earlier co-maintainer action.

Qix also says all tokens were immediately revoked while explaining that an existing CLI session could no longer recover his account. This passage supplies neither the actor nor a reliable defensive-revocation clock; it may describe attacker lockout and is not used as npm’s revocation endpoint. His 18-entry list only covers email notifications he received. By September 13 he reports publishing replacements for all remaining affected packages, partly to dislodge private-registry caches. No last browser-bundle infection or stolen-credential lifecycle is measured.

## Key numbers

First listed publish→removal confirmation≤6 h 47 m 44.657 s; account restoration~8 h 36 m after onset. 18 listed packages is explicitly incomplete.

## Methods and limits

Original maintainer testimony and relayed support statement, backed by immutable comment creation timestamps. Full discussion not preserved; full-text wanted. Related source advisory: https://github.com/debug-js/debug/security/advisories/GHSA-4x49-vf9v-38px .
