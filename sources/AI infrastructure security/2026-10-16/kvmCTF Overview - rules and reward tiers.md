---
type: source
kind: webpage
title: "kvmCTF Overview"
author: ["Google"]
publisher: "Google security-research"
link: "https://google.github.io/security-research/kvmctf/rules.html"
license: "Apache-2.0 (security-research repository)"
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

# kvmCTF Overview

## Provenance

Google’s live competition rules, found through its June 2024 launch announcement. Read the target, rewards, flags, eligibility, disclosure and documentation sections. This snapshot is not a ledger of awards.

## Who is behind it

Google operates the reward infrastructure and uses KVM in its services; this is authoritative for its own eligibility terms, with a provider interest in encouraging security research.

## Facts

- The full-escape offer is $250,000; arbitrary write $100,000; arbitrary read and relative write $50,000 each; DoS $20,000; relative read $10,000. Exact source text: "Full VM escape | $250,000" (Rewards). As of 2026-10-16; original source statement, not independently reproduced. ^f1

- The target snapshot uses host Linux 6.1.74, but the flaw must also reproduce in upstream mainline; QEMU, host-to-KVM and hardware flaws are excluded. Exact source text: "vulnerabilities must be reproducible" (Target: Linux LTS KVM). As of 2026-10-16; original source statement, not independently reproduced. ^f2

- Only the first eligible submission for a vulnerability earns a reward, and tiers do not stack. Exact source text: "rewards do not stack" (Rewards / Additional eligibility rules). As of 2026-10-16; original source statement, not independently reproduced. ^f3

- Payment requires public exploit submission after remediation; publication must occur within 90 days of vulnerability disclosure, with processing no sooner than 30 days. Exact source text: "within 90 days" (Note about making the exploit public). As of 2026-10-16; original source statement, not independently reproduced. ^f4

## Views

- Google intends this program to discover VM-reachable upstream KVM flaws and eventually test experimental mitigations; no effectiveness estimate is given. ^v1

## Summary

The rules define an observable guest-to-host proof and distinguish code execution from memory access and host denial of service. A captured flag alone does not settle the tier: Google reviews the actual vulnerability and impact. The lab is an intentionally documented, version-pinned target, not a measurement of compromise in a monitored cloud fleet. Mainline reproducibility and zero-day eligibility keep old distribution-only flaws out of the paid sample. The staged process keeps vulnerability details from Google until a patch is public, then requires a public exploit before payment. These incentives select for working demonstrations, but the posted amounts establish offers, not confirmed payouts or exploit-development costs.

## Key numbers

Rewards and non-stacking rule: f1, f3. Host version and mainline requirement: f2. Publication/payment clocks: f4.

## Methods and limits

No submission count, actual paid-award ledger, discovery-to-fix interval, active detector, response latency or annual flaw rate appears in these rules. KASAN findings can qualify for lower tiers without host code execution.
