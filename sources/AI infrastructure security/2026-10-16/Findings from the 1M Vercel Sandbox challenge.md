---
type: source
kind: post
title: "Findings from the $1M Vercel Sandbox challenge"
author: ["Riancho, Andy"]
issued: 2026-10-14
publisher: "Vercel"
link: "https://vercel.com/blog/findings-from-the-1-million-dollar-vercel-sandbox-challenge"
accessed: 2026-10-16
tier: 1
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Findings from the $1M Vercel Sandbox challenge

## Provenance

Original provider retrospective, found through October 2026 escape coverage; full article read. It is distinct from AIR’s VerCellBreak egress-relay article already in the library.

## Who is behind it

Vercel’s Principal Security Engineer reports on Vercel’s own bounty challenge and hired Trail of Bits review. Provider incentives favor assurance and favorable framing; the underlying independent audit and individual bounty records were not available here.

## Facts

- Vercel reports 1,285 submissions over two weeks and $242,000 paid in aggregate; its categories are 877 duplicates, 319 not applicable, 57 valid and 32 informative. Exact source text: "57 valid" (Vercel Sandbox findings). As of 2026-10-14; original source statement, not independently reproduced. ^f1

- Paulos Yibelo demonstrated host-memory leakage against live production sandboxes. Exact source text: "demonstrated against Vercel production sandboxes" (Leaking host memory). As of 2026-10-14; original source statement, not independently reproduced. ^f2

- Host crash and administrator-level host command execution were demonstrated on the researcher’s own machines matching the product configuration. Exact source text: "researcher’s own KVM and Firecracker machines" (Crashing the host and executing code on the host). As of 2026-10-14; original source statement, not independently reproduced. ^f3

- As of publication, upstream fixes remained privately reviewed and CVE identifiers were pending. Exact source text: "CVEs are pending" (Responsibly disclosing the kernel vulnerability). As of 2026-10-14; original source statement, not independently reproduced. ^f4

- A separate snapshot-boundary fix was shipped within one week; its cross-account demonstration used two researcher-owned accounts and required a victim’s secret internal snapshot key. Exact source text: "within a week" (Cross-tenant disk snapshot restore (with limits)). As of 2026-10-14; original source statement, not independently reproduced. ^f5

## Views

- Vercel treats guest-controlled control-plane metadata as untrusted and recommends independent host-side enforcement. It reports implementing the audit’s structural recommendations; confidence and independent post-fix validation are not quantified. ^v1

## Summary

The challenge produced several different kinds of boundary failure. The kernel report demonstrated real host-memory exposure in production; its stronger crash and code-execution demonstrations used matching private machines. This distinction matters when recording a production escape. Aggregate bounty spend is disclosed, but the article does not give Yibelo’s individual payout, so the frequently repeated $50,000 cannot be established from this source. Another report crossed account boundaries by changing snapshot metadata, with a known container-escape primitive inside the microVM and an orchestration trust defect above it. Its targeting prerequisite sharply limits extrapolation to unknown victims. Vercel also reports four engineer-weeks of independent review and 20 findings, which should not simply be added to the 57 valid bounty reports: one root cause overlapped. It says no report demonstrated access to customer data.

## Key numbers

1,285 reports = 877 + 319 + 57 + 32; $242,000 aggregate awards (f1). Snapshot repair within a week (f5). The 57 valid findings are not 57 VM escapes.

## Methods and limits

No attack-attempt denominator or monitor alert/stop timeline. Private CVEs and patches prevent independent technical attribution to KVM versus other host-kernel networking paths. No individual kernel award established. Provider mitigation is not the same clock as public upstream availability.
