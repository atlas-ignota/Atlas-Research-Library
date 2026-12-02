---
type: "source"
kind: "paper"
title: "Ordering Power is Sanctioning Power: Sanction Evasion-MEV and the Limits of On-Chain Enforcement"
author: ["Wu, Di","Bai, Yuman","Ren, Shoupeng","Zhang, Xinyu","Cao, Yiyue","Wang, Xuechao","Wen, Wu","Liu, Jian"]
issued: 2026-03-29
publisher: "arXiv"
link: "https://arxiv.org/abs/2603.27739"
arxiv: "2603.27739"
accessed: "2026-10-17"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Financial service restrictions and cryptocurrency recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition: "arXiv v2, 2026-05-03; substantive reading remains v2"
---

# Ordering Power is Sanctioning Power: Sanction-Evasion MEV and the Limits of On-Chain Enforcement

**Provenance.** Read v2 HTML's methods, findings, cases and limits. Required bib lookup failed twice with HTTP 429; metadata follows document header pending verification. First submitted March 29; v2 May 3, 2026.

**Who is behind it.** University security researchers at Zhejiang, HKUST(Guangzhou) and SunYat-sen; preprint, not an established peer-reviewed result.

## Facts

- Filtered sample is "1,990 USDT addresses and 123 USDC addresses" (§5.1). Ethereum only, November 2017–August 2025; original measurement. ^f1
- Zero balance at freeze: "146 addresses (7.34%)" USDT and "23 addresses (18.7%)" USDC (§5.1). These use filtered denominators, not every raw blacklist. ^f2
- An on-chain commit/execution window covers "116 material episodes totaling $73.7M" with "median delay of 5.3 hours" (§5.3 fn 2). Original historical measurement, not law-enforcement-request latency. ^f3

## Views

- Authors infer ordering competition impairs freezing; fee correlations alone are not causal identification (§5.3). ^v1

## Summary

Combines transaction reconstruction with case forensics and a separate game-theoretic model. Episodic pre-freeze outflow is not automatically proven criminal intent; rare final-block races differ from earlier migration.

## Key numbers

- Sample/zero-balance rates/window above; no table-dependent number used.

## Methods and limits

- Filters exclude recovery/testing, inaccessible/inert addresses. Off-chain decisions/requests unobservable (§3.3); v2 ends August 2025.
