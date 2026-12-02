---
type: source
kind: post
title: "Broken Trust: Fixed Supermicro BMC Bug Gains a New Life in Two New Vulnerabilities"
author: ["Ivanov, Anton"]
issued: 2025-09-24
publisher: "Binarly"
link: "https://www.binarly.io/blog/broken-trust-fixed-supermicro-bmc-bug-gains-new-life"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Broken Trust: Fixed Supermicro BMC Bug Gains a New Life in Two New Vulnerabilities

**Provenance.** Original patch-bypass research. Read the article from its embedded Next.js document because ordinary extraction returned only a title. Current page metadata dates it September 24, 2025; some contemporaneous coverage dates the story September 23. This note uses the publisher's retrieved metadata and does not assert the original first-public day.

**Who is behind it.** Binarly researcher Anton Ivanov reports vendor-confirmed findings and promotes Binarly's inspection platform. Mechanism demonstrations are original research; claims about near-zero scanner false positives are not supported by a benchmark in this post.

## Facts

- The CVE-2025-7937 bypass produced "persistent arbitrary code execution" during BMC boot (Revisiting CVE-2024-10237: The Incomplete Fix). As of September 2025; original proof of concept against X12STW-F firmware 01.06.17 and its validation logic, not a customer incident. ^f1

- On X13SEM-F, "only the bootloader (SPL + U-Boot) is checked" at BMC start (CVE-2025-6198: Another Logic, Another issue). As of September 2025; original analysis plus UART confirmation of a flashed modified kernel, showing limited boot coverage of that RoT implementation. ^f2

- The tested X13SEM-F could downgrade "from version 01.04.15 to version 01.02.33" (same section, observations). As of September 2025; original laboratory observation, not a fleet-wide downgrade claim. ^f3

## Views

- Binarly argues that validating attacker-controlled region maps is insufficient and that the complete boot chain needs protection. It recommends firmware updates, official-source verification, integrity checks, RoT enablement and monitoring, without quantified defense performance. ^v1

## Summary

The first new CVE bypasses the January fix by satisfying its allowlisted attributes while redirecting which firmware bytes are authenticated. The second attacks another Supermicro validation implementation on a board advertised with BMC RoT. Both require privileged BMC update access. The post reports Supermicro confirmation and release of proof-of-concept images. It establishes technical bypasses and persistence potential; it does not claim real-world exploitation or establish when all affected SKUs obtained corrected firmware.

## Key numbers

- CVE-2025-7937 and -6198 are two distinct follow-on findings; the version examples belong to their specific tested boards.

## Methods and limits

Proofs of concept and reverse engineering. Vendor September table versions differ from some builds discussed in the post; retain both records rather than silently reconciling them. See [[Supermicro September 2025 BMC patch advisory]] and [[Sticky Supermicro BMC bugs - final patches and remaining limits]].
