---
type: source
kind: post
title: "Preliminary Report: Cyber Attack on WazirX Multisig Wallet"
author: ["Shrivastava, Harshita"]
issued: 2024-07-18
publisher: "WazirX"
link: "https://wazirx.com/blog/preliminary-report-cyber-attack-on-wazirx-multisig-wallet/"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Preliminary Report: Cyber Attack on WazirX Multisig Wallet

**Provenance.** Original victim-company preliminary disclosure. Read current page: byline July 18, 2024 with modification date March 4, 2026. The current wording cannot be certified as unchanged since the incident.

**Who is behind it.** WazirX’s corporate communications, with direct financial and liability interests. Calls the event force majeure and stresses its own precautions; its interface explanation is preliminary, not a mutually accepted forensic finding.

## Facts

- The wallet had "six signatories—five from our WazirX team and one from Liminal" (Wallet Configuration). As of current edition of July 18 report; original corporate description. Normal workflow required three WazirX approvals followed by Liminal’s final approval: four total, not three-of-six. ^f1
- Company reports "a loss of funds exceeding $230 million" (Incident Overview). As of current edition; victim-company preliminary valuation, not a separately verified blockchain-vendor estimate. ^f2
- It says there was "a mismatch between the information displayed on Liminal’s interface and what was actually signed" (Nature of the cyber attack). As of current edition; original victim allegation, unresolved by this preliminary document. ^f3

## Views

- WazirX suspects payload replacement transferred wallet control to the attacker (Nature of the cyber attack). The word suspect is material: no initial-access artifacts or definitive location of compromise are supplied. ^v1

## Summary

This disclosure establishes the company’s account of the approval arrangement and its first explanation of what failed. Five WazirX owners and one Liminal owner formed the six-person set, while a normal transaction required three exchange signers plus the provider. The report also says destination whitelisting and Ledger hardware devices were in use. These are claims about the operational arrangement, not proof that all verification paths independently checked the same transaction.

WazirX attributes the loss to a mismatch between interface display and signed content and suspects a payload that transferred control. It does not establish stolen keys, malware on a named device, an insider, or a timeline from first compromise to discovery. The July 25 signing-process account and both parties’ subsequent investigation statements are necessary to assess these preliminary claims; they do not ultimately produce a public reconciled root cause.

## Key numbers

- Six owners, normal three-plus-one approvals (Wallet Configuration).
- More than $230 million preliminary company loss valuation (Incident Overview).

## Methods and limits

First-party preliminary explanation; page subsequently modified. No exact detection time or initial compromise date. See [[WazirX - Key Insights and Learnings]] and [[Liminal - Update on WazirX Incident]].
