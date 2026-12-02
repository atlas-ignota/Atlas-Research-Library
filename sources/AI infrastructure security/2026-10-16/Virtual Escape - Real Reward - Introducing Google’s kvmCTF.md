---
type: "source"
kind: "article"
title: "Virtual Escape; Real Reward: Introducing Google’s kvmCTF"
author: ["Pomonis, Marios"]
issued: "2024-06-27"
publisher: "Google Online Security Blog"
link: "https://security.googleblog.com/2024/06/virtual-escape-real-reward-introducing.html"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot escher 2026-10-16/Virtual Escape - Real Reward - Introducing Google’s kvmCTF.md"
---

# Virtual Escape; Real Reward: Introducing Google’s kvmCTF

## Provenance

Escher draft checked against the original announcement. The fetch helper omitted the article body; actual embedded HTML body was recovered and read. Linked program rules were not read.

## Who is behind it

Marios Pomonis, Google software engineer, describes the program Google operates. The source promotes hardening KVM through rewarded research.

## Facts

- Google says "we will not be rewarding exploits that use n-days vulnerabilities" (introductory explanation). Original June 27, 2024 program announcement; its scope is zero-day KVM guest-to-host vulnerabilities. ^f1

- The offered maximum is "Full VM escape: $250,000" (How it works, tiers). Original June 27, 2024 offer, not an observed payout; arbitrary write/read and denial of service have separate tiers. ^f2

## Views

- Google presents the rewards as a collaborative way to strengthen KVM's security boundary; no measured program effect is supplied. ^v1

## Summary

The launch announcement describes reserved access to one guest on a bare-metal host. A successful exploit produces a flag, and reports are evaluated individually. Some lower tiers can use a KASAN-enabled host. Google says technical details arrive after an upstream patch, alongside the wider community. These are program rules and offered rewards, rather than observations of paid bounties or a count of working escapes. The announcement is distinct from the existing library's program-overview/rules source.

## Key numbers

- Offered tiers: escape $250,000; arbitrary write $100,000; arbitrary read $50,000; denial of service $20,000 (reward list).

## Methods and limits

No exact kernel build, fix interval, operational detection rate, attacker cost or autonomous-agent evaluation. Announcement's linked rules not fully read.
