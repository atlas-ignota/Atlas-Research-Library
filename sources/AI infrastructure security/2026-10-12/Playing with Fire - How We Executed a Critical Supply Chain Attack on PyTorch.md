---
type: source
kind: post
title: "Playing with Fire – How We Executed a Critical Supply Chain Attack on PyTorch"
author: ["Stawinski IV, John"]
issued: 2024-01-11
publisher: "John Stawinski IV"
link: "https://johnstawinski.com/2024/01/11/playing-with-fire-how-we-executed-a-critical-supply-chain-attack-on-pytorch/"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Playing with Fire – How We Executed a Critical Supply Chain Attack on PyTorch

**Provenance.** Original disclosure with Adnan Khan; runner persistence, later-job credentials and mitigation caveats read. No credential values retained.

**Who is behind it.** Security/bounty researchers; forceful promotional framing and critical vendor assessment.

## Facts

- Persistent command/control used "the official GitHub runner agent binary" (Preparing the Payload). Original 2023 test; a merged typo fix enabled subsequent contributor workflows. ^f1
- Researchers captured a token from "an ongoing workflow with write permissions" (The Magical GITHUB_TOKEN). Original 2023 test of a later job on a compromised runner. ^f2

## Views

- Stawinski recommends approval for all outside collaborators and isolated ephemeral execution (Mitigations); not tested remediation. ^v1

## Summary

Network access to a legitimate CI service became a control channel under the researcher's organization. Runner persistence allowed fresh privileged credentials to be captured from later jobs. Token expiry alone therefore did not bound an already-established observer. The demonstrated release-name change was narrower than the potential malicious-release scenario.

## Key numbers

- Report submitted August 9, 2023; disclosure January 11, 2024 (Timeline/page).

## Methods and limits

Original authorized researcher account, not autonomous model behavior. Authors explicitly had not evaluated the new runner setup sufficiently to judge it.
