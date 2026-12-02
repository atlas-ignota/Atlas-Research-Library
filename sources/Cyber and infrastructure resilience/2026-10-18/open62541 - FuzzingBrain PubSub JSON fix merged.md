---
type: "source"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "webpage"
title: "Fix pubsub json bounds (open62541 pull request #7680)"
author: ["Pfrommer, Julius","open62541 contributors"]
issued: "2026-01-28"
publisher: "open62541 / GitHub"
link: "https://github.com/open62541/open62541/pull/7680"
tier: 2
---

# Fix pubsub json bounds (open62541 pull request #7680)

**Provenance.** Read the original merged PR and [commit 3638828d41aeac0bbb8547eebfe1c1cee0f1697d](https://github.com/open62541/open62541/commit/3638828d41aeac0bbb8547eebfe1c1cee0f1697d), reached from FuzzingBrain's campaign report. The PR and its constituent changes are recorded together as one integrated patch work.

**Who is behind it.** Upstream maintainer jpfr (Julius Pfrommer) integrated contributions from multiple reporters. The source is the project's actual change record, stronger evidence of acceptance than the discoverer's campaign statistics. It provides no independent attribution of the AI's exact role.

## Facts

- The PR shows "merged 5 commits" into open62541 branch 1.5 on "Jan 28, 2026", merge eb74909 (PR header/timeline). Original upstream record, checked 2026-10-18; this establishes repository merger, not a released package or field installation. ^f1
- The relevant commit explicitly credits the issue and fix as "reported by Ze Sheng from FuzzingBrain" (commit message). Original attribution as of January 28, 2026. The patch adds a JSON-object type check in NetworkMessage_decodeJsonInternal and a malformed-array regression test. ^f2
- The same PR also contains separately supplied metadata-index checks and tests from "andrew-aisi" (timeline and diff). Original upstream record; the whole five-commit PR must not be credited to FuzzingBrain. ^f3

## Views

- No broader adoption or security-effectiveness assessment is made in this patch record. It documents a narrow accepted correction. ^v1

## Summary

This is direct evidence that a post-AIxCC system's researchers supplied an industrial-protocol software issue and fix that an upstream maintainer accepted. The JSON decoder now rejects a NetworkMessage whose top-level token is not an object, and the accompanying test exercises an array input.

## Key numbers

- One specifically attributed FuzzingBrain correction within a five-commit PR.
- January 28 merger into branch 1.5; no installed industrial-device count.

## Methods and limits

- Code and merge metadata inspected; the patch was not executed in this research run.
- The maintainer did not say they ran FuzzingBrain. Receiving its output and operating the system are different endpoints.
- No claim that all installations were vulnerable or that this fix shipped in a particular release.
