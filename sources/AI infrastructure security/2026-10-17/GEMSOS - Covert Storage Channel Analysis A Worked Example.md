---
type: "source"
kind: "paper"
title: "Covert Storage Channel Analysis: A Worked Example"
author: ["Levin, Timothy E.","Tao, Albert","Padilla, Steven J."]
issued: "1990"
publisher: "Proceedings of the 13th National Computer Security Conference, Volume 1"
link: "https://csrc.nist.gov/files/pubs/conference/1990/10/01/proceedings-13th-national-computer-security-confer/final/docs/1990-13th-ncsc-proceedings-vol-1.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Covert Storage Channel Analysis: A Worked Example

**Provenance.** Original paper, printed pp.10–19 in NIST proceedings, found through a security-history reading list. Read methods and bandwidth-estimation passages. The byline is Albert Tao, despite the reading list's Yao spelling.

**Who is behind it.** Gemini Computers' Levin/Tao and TIS's Padilla, reporting work performed at Gemini. Vendor analysis supporting a then-ongoing A1-targeted evaluation; not itself the final certificate.

## Facts

- To choose the fastest feasible call pair, "the speed of each kernel call was tested" (p.16). Original method account, 1990. ^f1
- Actual estimates and exploitation scenarios are "proprietary" and omitted (p.16). Original disclosure limitation, 1990; no public measured capacities here. ^f2

## Views

- Authors recommend reducing analysis to direct illegal flows where those flows can be limited/audited; informal output-order analysis can cross-check formal results (pp.16–18). ^v1

## Summary

A reduced shared-resource matrix connects illegal flows to candidate reader/writer calls. Primitive-speed tests inform maximum-rate estimates; configuration can close resource-exhaustion paths. Numerical results remain private.

## Key numbers

No public channel bandwidth.

## Methods and limits

Vendor account, selected methods read; no independent reproduction.
