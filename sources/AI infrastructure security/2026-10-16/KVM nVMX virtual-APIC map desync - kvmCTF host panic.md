---
type: source
kind: report
title: "KVM nVMX virtual-APIC map desync host NULL-pointer dereference"
author: ["Google security-research contributors"]
publisher: "Google security-research / GitHub"
link: "https://github.com/google/security-research/blob/master/pocs/linux/kvmctf/no-cve-vmx_guest_apic_has_interrupt/docs/vulnerability.md"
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

# KVM nVMX virtual-APIC map desync host NULL-pointer dereference

## Provenance

Original contributed vulnerability document read in Affected product, Summary, demonstration outcome and Disclosure/fix status; companion exploit notes read for threat model only. No code executed. Repository directory snapshot returned this one named submission folder plus README, not an award ledger.

## Who is behind it

Research submission hosted in Google’s public repository, crediting Theori’s Taeyang Lee for the original report and a later contributor for the stable backport. Hosting/merging is not independent proof of every reported outcome or payment.

## Facts

- The result is a nested-VMX guest-triggered host kernel panic, not host code execution. Exact source text: "the L0 host kernel
panics" (Summary). As of 2026-10-16; original source statement, not independently reproduced. ^f1

- The document reports local reproduction 2/2 and a host takedown during a reserved kvmCTF slot on 18 June 2026. Exact source text: "reserved kvmCTF slot (2026-06-18)" (Demonstration outcome). As of 2026-10-16; original source statement, not independently reproduced. ^f2

- The sink was already removed upstream around 6.11; the relevant backport reached 6.1.177 on 4 July 2026. Exact source text: "tagged 2026-07-04" (Disclosure and fix status). As of 2026-10-16; original source statement, not independently reproduced. ^f3

- No CVE had been assigned according to this document. Exact source text: "has not assigned a CVE" (Disclosure and fix status). As of 2026-10-16; original source statement, not independently reproduced. ^f4

## Views

- The contributors distinguish a stale LTS vulnerability from upstream code already changed and credit prior discovery explicitly. No full-escape or measured detector claim is made. ^v1

## Summary

This is concrete evidence that a kvmCTF submission can be a host denial of service with no CVE, rather than a full escape. The source also documents a substantial stable-branch lag after an upstream refactor removed the vulnerable path without a security-fix tag. It reports a prior public explanation in March 2026 and a June stable-backport effort. Those details matter when comparing the current zero-day/mainline eligibility rules: the presence of this submission in the repository cannot itself establish that it received a normal award. Public hosting, a successful panic and a paid $20,000 DoS tier are separate facts.

## Key numbers

Local lab 2/2 crashes; kvmCTF host takedown 2026-06-18; backport sent 06-19; fixed stable tag 07-04, 15 calendar days later (reader calculation).

## Methods and limits

No paid amount, first private report, runtime alert or response latency. A fatal crash is observable, but no independent monitor is reported. Current mainline/zero-day rules do not by themselves resolve eligibility for this historical submission.
