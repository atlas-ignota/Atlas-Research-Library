---
type: source
kind: post
title: "Salesloft Drift security notices and Mandiant investigation updates"
author: ["Salesloft"]
publisher: "Salesloft Trust Center"
link: "https://trust.salesloft.com/?uid=Important+Update+Regarding+Drift+Security"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Salesloft Drift security notices and Mandiant investigation updates

**Provenance.** Read the operator portal's initial notification, scoped update, broader API-key instructions and September 6 investigation account. Treat notices as one continuing disclosure work. Current portal metadata stamps many old notices April 17, 2026; omitted issued rather than assigning that migration date to the incident.

**Who is behind it.** Breached software vendor, later using Mandiant and Coalition. Commissioned reviewers are external specialists, not a regulator.

## Facts

- The initial notification excluded Drift customers without Salesforce; the scoped update repeated "did not impact customers who do not use our Drift-Salesforce integration" (Drift/Salesforce Security Update). Original claim, contemporaneously dated August 26, 2025 in GTIG's linked account and contemporary reporting. ^f1
- Later instructions require customer-managed integration API-key replacement; the September 6 account reports GitHub access in March–June, followed by Drift AWS token theft (ACTION NEEDED; Update on Mandiant investigations: "download content from multiple repositories"). Original operator/commissioned findings, as of September 6, 2025. ^f2
- The final summary gives an "intrusion timeline" March 22–September 5 and investigation completion September 30, 2025 (Summary of the Mandiant Investigation). Original later summary as of that completion; not an August-only intrusion. ^f3

## Views

- Salesloft's later Drift Status Update tells all Drift customers to treat every integration and related data as potentially compromised. Precautionary scope, not proof of exploitation of each integration. ^v1

## Summary

The Salesforce exclusion was overtaken by GTIG's August 28 evidence of Google Workspace access: two days after the August 26 account, eight after the initial August 20 notice (publication independently recorded by Cloudflare). The portal no longer preserves reliable publication dates for every intervening notice, so it does not establish the exact day Salesloft itself withdrew that exclusion.

## Key numbers

- September 6 root-cause account: 17 days after August 20, 11 after August 26. GTIG's cross-integration expansion: two days after August 26.

## Methods and limits

Portal timestamps and Mandiant engagement dates conflict: September 6 text says August 28, final summary August 26. Do not silently resolve this. No public complete victim census or raw vendor log set.
