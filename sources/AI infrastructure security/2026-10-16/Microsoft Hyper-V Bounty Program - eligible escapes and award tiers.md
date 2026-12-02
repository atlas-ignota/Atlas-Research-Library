---
type: source
kind: webpage
title: "Microsoft Hyper-V Bounty Program"
author: ["Microsoft Security Response Center"]
publisher: "Microsoft"
link: "https://www.microsoft.com/en-us/msrc/bounty-hyper-v"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Microsoft Hyper-V Bounty Program

## Provenance

Official current program terms read, including RCE table, exclusions and revision history. Nested table cells were checked in HTML: the line-separated Yes/No and quality values align positionally within one row. No issue date inferred from the revision history.

## Who is behind it

Microsoft sets this defensive bounty and sells the affected hypervisor/cloud services. Authoritative program conditions, not evidence of how much each discovered CVE earned.

## Facts

- High-quality L1 RCE with a functioning exploit can earn up to $250,000; without one the high-quality maximum is $200,000. Exact source text: "Maximum Award (USD)" (Bounty Awards / L1 Guest Escape). As of 2026-10-16; original source statement, not independently reproduced. ^f1

- L2 nested escapes have lower maximum offers: $150,000 with a high-quality working exploit, $100,000 without. Exact source text: "L 2 Guest Escape" (Bounty Awards). As of 2026-10-16; original source statement, not independently reproduced. ^f2

- Host-origin flaws are excluded; attacks on virtualized networking such as VMSwitch remain in scope. Exact source text: "VMSwitch) are in scope" (Out-of-scope submissions). As of 2026-10-16; original source statement, not independently reproduced. ^f3

## Views

- Microsoft differentiates report quality and a functioning exploit when pricing RCE. Awards can change at its discretion; no forecast or confidence interval is stated. ^v1

## Summary

The table is useful for distinguishing a vulnerability report from an exploit: both can receive substantial awards, but the functioning-exploit cell is higher. L1 and L2 identify different isolation boundaries and should not be merged. Host network services and RDP-triggered issues are separated from the hypervisor program, while virtual network-switch flaws remain eligible. Current terms can therefore help interpret reported payments only if the applicable historical rules and report quality are known. A separate 2021 annual review confirms a $200,000 Hyper-V award without identifying its bug; it cannot be matched to a particular CVE from these terms.

## Key numbers

L1 high-quality RCE: $250k working / $200k non-working; medium/low non-working $100k/$50k. L2 high-quality: $150k/$100k. High-quality host DoS up to $15k, information disclosure $25k (Bounty Awards).

## Methods and limits

Offered maxima, not paid amounts or annual submission counts. No repair-time or detection data. Revision history extends to April 2026; older award reports must not be assigned current terms automatically.
