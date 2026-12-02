---
type: source
kind: post
title: "WazirX Cyber Attack: Key Insights and Learnings"
author: ["Shrivastava, Harshita"]
issued: 2024-07-25
publisher: "WazirX"
link: "https://wazirx.com/blog/wazirx-cyber-attack-key-insights-and-learnings/"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# WazirX Cyber Attack: Key Insights and Learnings

**Provenance.** Detailed victim-company follow-up, read in its July 25 / September 6 edition. Separately records procedures and rival hypotheses before the claimed laptop-forensic result. Bibliography from the page.

**Who is behind it.** Affected exchange, seeking to defend its own systems and locating the more likely cause at supplier Liminal. This is a corporate account, with no attached forensic report. It acknowledges an alternative device-malware hypothesis and says a final conclusion awaits forensics.

## Facts

- The attack obtained signatures from "three WazirX signers and one from Liminal" (Multi-Signature Wallet Structure). As of September 6, 2024 edition; original company statement. Actual signatures are established in its account; theft of four private keys is not. ^f1
- The three signing devices were in "three different locations with three different internet connections" (Signing Process). Each used its own hardware wallet; two devices were primarily for signing and one was a work device. As of this edition; original operator description. ^f2
- Operators "relied on the transfer details displayed on the Liminal website" because their hardware signing flow did not show token/destination detail (Note on ERC20 Transactions). As of this edition; company describing its workflow, not an independent finding that every hardware wallet has this limitation. ^f3
- The company dates attacker-contract creation to "July 10, 2024", but says "these had no interaction with the WazirX wallet until July 18, 2024" (Important to Note). As of this edition; corporate interpretation of public chain events. That gap is not eight days of proven internal access. ^f4
- The website "mandatorily requires two-factor authentication (2FA)"; other stated precautions included bookmarks, Google login, hardware wallets and destination whitelisting (Signing Process / Detailed Signing Process). As of this edition; original provider-user account. These controls’ presence does not establish semantic independence of approvals. ^f5

## Views

- WazirX prefers a breach of Liminal infrastructure over compromise of all three signing devices, while explicitly awaiting conclusive forensic results (Preliminary Findings). This is an interested hypothesis, contradicted by Liminal’s preferred explanation. ^v1

## Summary

The report is useful because it separates physical distribution of signers from the software information on which they relied. Three geographically separated people using separate hardware devices approved transactions through Liminal’s interface; the exchange says it depended on the website to interpret token and destination details. Bookmarks and multifactor login addressed access to the intended service, but did not independently establish that the intended service displayed the same content each person signed.

It confirms acquisition of three WazirX signatures plus a final provider signature. A malicious control-changing transaction could therefore be authorized without demonstrating that the corresponding private keys had been extracted. WazirX favors supplier compromise but expressly leaves device malware as an alternative. Its July 10 attacker-contract date is a preparation event outside the wallet, not an established initial compromise of WazirX or Liminal.

The document is a detailed first-party description, not a released forensic study. It provides no exact first-access or detection latency, and does not resolve how destination policies and final provider approval were defeated. Read it alongside Liminal’s transaction-sequence account and both parties’ later scoped negative findings.

## Key numbers

- Three exchange signatures plus one provider signature; three locations/connections (wallet and signing sections).
- July 10 contract creation; July 18 first interaction according to WazirX (Important to Note).

## Methods and limits

First-party process description and preliminary chain interpretation. No raw device images or full forensic report. General statements about hardware-wallet behavior should stay tied to this reported signing setup.
