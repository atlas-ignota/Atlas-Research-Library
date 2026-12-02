---
type: source
kind: post
title: "The Ronin Bridge Is Open 🌱"
author: ["Ronin Network"]
issued: 2022-06-28
publisher: "Ronin Network"
link: "https://blog.roninchain.com/p/the-ronin-bridge-is-open-"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Ronin Bridge Is Open 🌱

**Provenance.** Operator’s reopening announcement, read in full. **Source discrepancy:** it says the assets were drained March 29, whereas the original alert and April postmortem distinguish March 23 theft from March 29 discovery. Preserve that error in the archived text; do not use it to redatetime the theft.

**Who is behind it.** Ronin/Sky Mavis, seeking to restore use and confidence. Claims successful internal and Verichains/CertiK audits; the underlying audits are linked but were not examined in this run. New-control deployment is self-reported, not an adversarial effectiveness evaluation.

## Facts

- Service resumed: "the Ronin Bridge is officially open and ready for use" (opening). As of June 28, 2022; original operator announcement. ^f1
- Ordinary withdrawal threshold became "70% of validator signatures"; withdrawals at or above $1 million require "90% of validator signatures" (Ronin Circuit-Breaker System). As of June 28; original design/deployment statement. ^f2
- At or above $10 million the scheme adds "human review", and a withdrawal is "subject to a 7-day review process" (same section). As of June 28; original statement. These are transaction thresholds and review time, not measured detection performance. ^f3
- The "initial daily withdrawal limit is set to $50M"; it "can be reset by an administrator" and tier-three withdrawals are excluded (Daily Withdrawal Limits). As of June 28; original implementation claim with explicit override and scope. ^f4
- Governance uses "a decentralized voting mechanism" and governors can change validators, contracts and thresholds (Introducing Governors); the governance process is distinct from withdrawal validation. As of June 28; original design statement. ^f5

## Views

- Ronin describes its circuit breaker as a contingency against large suspicious withdrawals. The announcement provides architecture and limits, not a replay test showing the March attack would have been detected or prevented. ^v1

## Summary

The announcement confirms reopening and describes how the bridge changed after the March theft. Its most concrete change is tiered authorization: larger withdrawals require more validator signatures, and the largest also require human review and a seven-day delay. A daily withdrawal cap introduces an additional bound, though administrators can reset it and the largest reviewed transactions fall outside that cap. Those exceptions matter when treating the number as a maximum possible loss.

The governance upgrade separately assigns authority over validator membership, contract upgrades and thresholds. That distinguishes ordinary transaction approval from control over the approval system itself. The article reports completion of three audits and full backing of user assets, but its asset-recovery discussion explicitly leaves the Axie DAO treasury undercollateralized. Neither the audit count nor repayment certifies independence of the new security domains.

This is a useful implemented-remediation endpoint, more concrete than the April roadmap. It still supplies no attacker simulation, measured monitoring latency or verified eradication account. Its mistaken theft date also illustrates why an operator’s later recap should be checked against its original dated disclosure.

## Key numbers

- 70% ordinary / 90% at ≥$1 million; ≥$10 million adds human review and seven days (Circuit-Breaker System).
- $50 million initial daily cap, with administrator reset and tier-three exclusion (Daily Withdrawal Limits).

## Methods and limits

Corporate deployment description. No independent control-effectiveness results read here; underlying audit reports remain leads. Theft-date inconsistency explicitly flagged above.
