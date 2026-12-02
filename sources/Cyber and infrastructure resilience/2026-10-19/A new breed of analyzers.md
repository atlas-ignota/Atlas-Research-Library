---
type: source
kind: post
title: "A new breed of analyzers"
author: ["Stenberg, Daniel"]
issued: 2025-10-10
publisher: "daniel.haxx.se"
link: "https://daniel.haxx.se/blog/2025/10/10/a-new-breed-of-analyzers/"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A new breed of analyzers

**Provenance.** Read complete maintainer narrative via fetch-source; positive AI-discovery reception alongside the slop accounts.

**Who is behind it.** curl lead developer directly processed these submissions; AI/human contribution is not independently known.

## Facts
- Big Sleep reported a valid curl vulnerability August 11, 2025. "The entire reporting process felt very human" (It started with sleep). As of October 10, 2025; original recipient account; see [[Curl CVE-2025-9086 - Big Sleep report and released fix]]. ^f1
- Rogers's initial ZeroPath-assisted list exceeded 200 candidates; maintainers merged "about 50 separately identifiable bugfixes" (ZeroPath; 25% something). Same date; original. Unmerged items included minor disagreements as well as false positives. ^f2
- Subsequent Rogers/Aisle lists brought suspects to "over four hundred"; initial-list processing took a couple of days (A minor tsunami). Same date; original. These are candidate defects, not CVEs. ^f3

## Views
- Stenberg welcomes the quality and constructive relationships, describing evolutionary improvement rather than a demonstrated revolution in repair throughput. ^v1

## Summary
AI assistance uncovered code neglected by build-dependent analyzers. Most accepted changes were ordinary bugs. Skilled human cooperation made the reports useful.

## Key numbers
- Over 200 initial candidates; roughly 50 merged bugfixes (f2).

## Methods and limits
Maintainer account; no complete adjudication ledger or controlled productivity comparison.
