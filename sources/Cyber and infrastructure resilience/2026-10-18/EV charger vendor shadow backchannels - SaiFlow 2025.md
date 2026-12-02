---
type: "source"
kind: "post"
title: "Exploiting Hidden Supply-Chain Vulnerabilities to Attack EV Chargers and CPOs"
author: ["Saposnik, Lionel Richard"]
issued: "2025-09"
publisher: "SaiFlow"
link: "https://www.saiflow.com/blog/exploiting-hidden-supply-chain-vulnerabilities-to-attack-ev-chargers-and-cpos"
tier: 2
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-vehicle charging attacks, grid models and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Exploiting Hidden Supply-Chain Vulnerabilities to Attack EV Chargers and CPOs

**Provenance.** Original vendor research, found through charger back-end searches; read the full fetched research post. Vendors remain unnamed pending complete patches. No full text: plain "All rights reserved" and no reuse licence; footer says "All rights reserved."

**Who is behind it.** SaiFlow sells security monitoring and access controls for charging networks; the post promotes those products. It describes original traffic and app analysis, but unnamed products and absent population counts constrain independent verification.

## Facts

- The proxy case reconstructs "start (charging) transactions, stop, reset, set max output current" messages (§1). Ownership authorization was missing, and vendor channels continued carrying commands even after the operator selected another CSMS. Original tests reported September 2025. ^f1
- In a separate proprietary MQTT design, "The credentials are the same for all the mobile app users" (§3). The authors report cross-customer command access; no credentials are retained here. Original disclosure, September 2025. ^f2

## Views

- SaiFlow judges any connected charger of the affected vendor potentially controllable, including private fleets. It recommends treating manufacturer management paths as part of operator risk assessment (summary). No vendor names, device count, concurrent charging MW, grid base or synchronized fleet demonstration is supplied. ^v1

## Summary

An operator's chosen CSMS is not necessarily the charger's only authority. The disclosed architectures retain manufacturer management paths that bypass the operator's daily-control service. The research supports cross-customer command reach, while the claim of grid harm remains an assessment. Reachable installed devices and simultaneously switchable load remain unquantified.

## Key numbers

No affected population or aggregate MW is disclosed.

## Methods and limits

App/traffic analysis and message reconstruction; unnamed vendors, incomplete remediation status and no independent reproduction or fleet-load experiment.
