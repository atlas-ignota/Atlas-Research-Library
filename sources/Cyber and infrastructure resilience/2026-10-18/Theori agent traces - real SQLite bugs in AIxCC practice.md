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
kind: "post"
title: "Inside the brain of a hacking robot: Exploring traces"
author: ["Xint"]
issued: "2025-08-08"
publisher: "Theori"
link: "https://theori.io/blog/exploring-traces-63950"
tier: 2
---

# Inside the brain of a hacking robot: Exploring traces

**Provenance.** Read the developer's trace walkthrough, particularly SQLite and FreeRDP; separately opened the linked original SQLite check-in. Located from RoboDuck's architecture article.

**Who is behind it.** Xint/Theori showcases its own agents through selected successful traces. It exposes useful mechanisms but not an unbiased sample or independent full-run audit.

## Facts

- SQLite results came from an AIxCC "practice round", and at least two unintended crashes were security-critical: "These have been fixed on August 5th by SQLite" (SQLite). Original team account as of August 8, 2025; do not add these to the scored-final eighteen without cohort reconciliation. ^f1
- The linked [SQLite check-in 642e89191d](https://sqlite.org/src/info/2025-08-05T01:53z), by drh at 2025-08-05 01:53:03.565, records "Improved defenses against corrupt ZIP archives in the zipfile extension." (Overview). Original upstream record independently verifies a code change; Theori's attribution and count remain from its account. The page also shows a branch-3.50 backport at 01:58. ^f2
- A FreeRDP case was a real bug "fixed upstream" after the competition fork (FreeRDP). Original team disclosure as of August 8; rediscovery of a historical-fork bug is different from a newly unpatched upstream zero-day. ^f3

## Views

- Theori argues repository-aware agents can construct structured SQL/ZIP inputs that are difficult to reach with generic fuzzing. Selected trajectories support a mechanism, not a quantified comparison with well-targeted fuzzing. ^v1

## Summary

The walkthrough helps distinguish seeded bugs, real unpatched bugs and real bugs already repaired upstream. Its SQLite examples involved both SQL construction and ZIP extension behaviour. The separate upstream check-in corroborates repair activity but does not prove SQLite maintainers installed or operated RoboDuck themselves.

## Key numbers

- At least two security-critical SQLite bugs claimed from practice; August 5 upstream change and backport independently visible.

## Methods and limits

- Selected trajectories; no full false-positive, cost or latency distribution.
- The check-in does not itself name Theori; discovery attribution requires the developer account.
- Full text unavailable: plain "All rights reserved" and no reuse licence on the article.
