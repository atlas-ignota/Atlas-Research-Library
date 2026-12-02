---
type: source
kind: post
title: "Harmony’s Horizon Bridge Hack"
author: ["Barrett, Matthew"]
issued: 2022-06-24
publisher: "Harmony on Medium"
link: "https://medium.com/harmony-one/harmonys-horizon-bridge-hack-1e8d283b6d66"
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

# Harmony’s Horizon Bridge Hack

**Provenance.** Original June 24 article with updates through July 14, read on Medium. Helper returned 403, so full text remains wanted. Each claim below is dated to its update, rather than to the original publication date.

**Who is behind it.** Affected operator; June 25 update attributes findings to founder Stephen Tse and the response team. Confidential investigative detail was withheld; the public article does not provide the underlying forensic report.

## Facts

- Harmony says "no single machine had access to multiple plaintext keys" (June 25, Update #2). As of June 25, 2022; original provider statement. The same update says passphrase/KMS encryption was present and attackers nevertheless accessed/decrypted multiple keys. ^f1
- It reports mitigation "to a 4-of-5 multisig" (June 25, Update #2). As of June 25; original completed-change claim for the Ethereum side. This does not by itself establish the preincident owner count. ^f2
- Original narrative dates operator notification to "June 23, 2022" and describes eleven extraction transactions around 5:30 AM, labelled PST (original narrative). As of June 24; original approximate chronology. The August report’s precise 11:06:46 UTC theft time does not match this clock; no silent reconciliation or exact detection interval is justified. ^f3

## Views

- Harmony emphasizes that more investigative detail cannot yet be shared and promises a complete breakdown later. This limits what the early encryption and custody claims can establish about actual separation. ^v1

## Summary

The rolling update is useful because it records the bridge’s initial response before the August postmortem. It describes keys encrypted with both a passphrase and a key-management service, plus a claimed separation preventing any one machine from holding multiple plaintext keys. The reported theft nevertheless required access to several usable keys. The disclosure does not establish whether those boundaries failed through credential reuse, privilege overlap, live key operations or some other route.

The June 25 update reports increasing the Ethereum-side signing requirement to four of five. Later entries concern tracing, bounties and restitution planning; they are not evidence that a more fundamental independence problem was fixed. The original narrative gives an approximate PST theft clock that conflicts with the later detailed UTC chronology, and does not separately provide a precise detection timestamp. Its custody assurances and response timing should therefore remain attributed to the dated update, with the unresolved mechanism and clock discrepancy visible.

## Key numbers

- Four-of-five reported after the incident (June 25 Update #2).
- Eleven extraction transactions in original narrative; approximate PST clock conflicts with later postmortem.

## Methods and limits

Evolving operator statements; no underlying forensic artifacts. Short direct quotations only because access was through the web tool. The article’s withholding of undisclosed details does not classify the public post as confidential.
