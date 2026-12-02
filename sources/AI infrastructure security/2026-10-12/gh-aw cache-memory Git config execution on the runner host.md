---
type: source
kind: report
title: "gh-aw: cache-memory restores an attacker-controlled .git/config and executes a git filter driver on the runner host"
author: ["GitHub","DolevTaler"]
issued: 2026-08-16
publisher: "GitHub Security Advisory"
link: "https://github.com/github/gh-aw/security/advisories/GHSA-gh77-fhfh-2mc5"
report-number: "GHSA-gh77-fhfh-2mc5"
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

# gh-aw: cache-memory restores an attacker-controlled .git/config and executes a git filter driver on the runner host

**Provenance.** Vendor advisory carrying the researcher's local reproduction; summary, tests, persistence, bounds and remediation read. Contains quoted agent prompts, omitted here.

**Who is behind it.** DolevTaler credited as reporter; GitHub published affected/patched versions. Not a live-model experiment.

## Facts

- "26 assertions" passed against shipped scripts (PoC). Original August 2026 local tests; hook cleanup worked, but cached Git filter configuration executed before the sandbox. ^f1
- Reproduction observed "three successive restores" (T5); tar round-trip to a fresh path also executed (T13). Original local experiment, August 2026. ^f2
- Patched version is "v0.87.0"; affected versions ≤0.86.2 (header). Original August 16, 2026 advisory. ^f3

## Views

- Reporter recommends reinitializing restored Git metadata before checkout/merge (Remediation); stronger than filtering individual execution keys. ^v1

## Summary

An immutable entry can still carry hostile state into later runs through prefix restoration. Working-tree extension checks and hook removal missed untracked configuration consumed by trusted startup scripts. Same-integrity namespaces stayed separate; this was sandbox-to-host execution within a namespace.

## Key numbers

- 26 assertions; three repeated restores; see f1–f3.

## Methods and limits

WSL2 Ubuntu container. No real hosted cache cycle, live-model seeding or published patch-regression result.
