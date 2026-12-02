---
type: source
kind: post
title: "Compromised PyTorch-nightly dependency chain between December 25th and December 30th, 2022."
author: ["PyTorch Foundation"]
issued: 2022-12-31
publisher: "PyTorch"
link: "https://pytorch.org/blog/compromised-nightly-dependency/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Compromised PyTorch-nightly dependency chain between December 25th and December 30th, 2022.

**Provenance.** Read the maintainer's complete incident account via the prescribed fetch helper; found through supply-chain searches.

**Who is behind it.** Affected project's self-report; original malware analysis, without an independently audited victim inventory.

## Facts

- Linux nightly installations during December 25–30 could select an attacker-controlled PyPI dependency ahead of PyTorch's index. Execution required import: "not PyTorch’s default behavior" (How to check). Original account, as of December 31, 2022. ^f1
- The payload read environment variables, SSH files and other small files, uploading via "encrypted DNS queries" (What we know). The limit was "files less than 99,999 bytes"; home-directory collection covered the first 1,000 files. Original binary analysis, same date. ^f2
- "stable packages are not affected" (opening). Original scope statement, same date. ^f3

## Views

- PyTorch recommends removing affected packages and changed the dependency name. ^v1

## Summary

An actual dependency-confusion incident reached developer systems and provided a credential-theft route. Its documented payload targeted small files; it does not establish bulk checkpoint theft.

## Key numbers

- December 25–30 exposure; file cutoff 99,999 bytes; first 1,000 home files (Facts).

## Methods and limits

Maintainer analysis of one payload; no confirmed frontier-lab victim or weights inventory.
