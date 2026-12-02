---
type: source
kind: post
title: "[FFmpeg-devel] fuzzer and security issues"
author: ["Niedermayer, Michael"]
issued: 2025-08-08
publisher: "FFmpeg-devel mailing list"
link: "https://ffmpeg.org/pipermail/ffmpeg-devel/2025-August/347576.html"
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

# [FFmpeg-devel] fuzzer and security issues

**Provenance.** Read original maintainer mailing-list message through fetch-source; found through Big Sleep reception searches.

**Who is behind it.** FFmpeg developer Michael Niedermayer asks contributors for help with a live security queue. Direct recipient account, no independent workload audit.

## Facts
- FFmpeg has "17 open security vulnerabilities in ossfuzz" (some statistics). As of August 8, 2025; original snapshot. Several already have fixes; one is in external libopus. ^f1
- There are "57 open issues (not limited to security) in ossfuzz" (same section). Same date; original all-origin backlog, not 57 AI reports or necessarily 57 unfixed bugs. ^f2
- Niedermayer identifies new reports as "google big sleep" and says the continuous security stream contributes to release 8.0 lateness (following paragraphs). Same date; original maintainer attribution without isolating AI's contribution. ^f3

## Views
- He asks contributors with access to coordinate and help fix issues; those without access can request it. ^v1

## Summary
The message supplies a dated project backlog and a concrete release-scheduling consequence alongside the arrival of AI reports.

## Key numbers
- Seventeen security issues within 57 total open issues (f1–f2).

## Methods and limits
Counts include already-developed fixes and external code; no AI-specific validity or repair-time denominator.
