---
type: source
kind: report
title: "北朝鮮を背景とするサイバー攻撃グループ TraderTraitor による暗号資産関連事業者を標的としたサイバー攻撃について"
author: ["National Police Agency of Japan"]
issued: 2024-12-24
publisher: "National Police Agency of Japan"
link: "https://www.npa.go.jp/bureau/cyber/pdf/020241224_pa.pdf"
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

# 北朝鮮を背景とするサイバー攻撃グループ TraderTraitor による暗号資産関連事業者を標的としたサイバー攻撃について

**Provenance.** Japanese NPA’s original incident-attribution release, read in full. English companion, also read: [FBI/DC3/NPA identification of TraderTraitor responsible for DMM theft](https://www.fbi.gov/news/press-releases/fbi-dc3-and-npa-identification-of-north-korean-cyber-actors-tracked-as-tradertraitor-responsible-for-theft-of-308-million-from-bitcoindmmcom), issued December 23, 2024. NPA’s release and linked Japanese provisional translation were published December 24; retain the different publication dates. The companion is linked here rather than multiplied into another near-duplicate incident note.

**Who is behind it.** Japanese national police, reporting joint attribution with FBI and DC3 after domestic investigation/analysis. Public statement without underlying forensic images, logs or attribution intelligence. English and Japanese wording are not treated as identical confidence formulations.

## Facts

- Late-March recruiter impersonation sent a Ginco employee a malicious Python script disguised as a pre-employment test (p.1, first bullet): "令和６年３月下旬". As of December 24, 2024; original joint-investigation disclosure. This dates the approach, not an exact device-compromise time. ^f1
- From after mid-May, attackers used session cookies to impersonate the employee and access Ginco’s unencrypted communications system (p.1, second bullet): "令和６年５月中旬以降". As of December 24; original government account. ^f2
- The English companion says actors "likely" manipulated a legitimate DMM transaction request in late May, with loss of "4,502.9 BTC, worth $308 million" (FBI main narrative). As of December 23; official attribution/valuation with an explicit causal qualifier. Japanese p.1 likewise reports 4,502.9 BTC and an approximately ¥48.2 billion contemporary valuation. ^f3
- Agencies attribute the theft to "TraderTraitor"/DPRK (p.1 opening). The English companion describes targeting multiple employees as a general campaign characteristic, not a finding of several independently stolen DMM signing keys. As of December 23/24; original official attribution. ^f4

## Views

- Agencies pledge continued disruption of DPRK revenue theft and refer businesses to a separate mitigation advisory. This release does not establish a numeric signer threshold, actual stolen-key count or voluntary insider involvement. ^v1

## Summary

The account traces the incident through a wallet-software supplier rather than presenting it as a cryptographic attack on threshold signing. A recruiter impersonation approached a Ginco employee in late March with a malicious coding exercise. By after mid-May, the attacker could impersonate that employee using session-cookie data and access a communications system. The English joint release assesses that the attacker likely used this access to manipulate a legitimate DMM employee transaction request in late May. The authorities attribute the resulting theft to DPRK TraderTraitor activity.

The dates identify successive stages, not an exact continuous dwell-time measurement. The release does not say when the device was first compromised, when the theft was first detected, how many people were required to sign, or how many private keys were extracted. Ginco’s January report adds observed production-access dates and a more specific account of communication tampering. The finance regulator’s September order independently describes weak separation of DMM signing and key management. Those records qualify any description of DMM as a successfully implemented independent threshold-custody scheme.

## Key numbers

- 4,502.9 BTC; approximately ¥48.2 billion in NPA p.1, $308 million in English companion. Valuations are official contemporary estimates, not independently audited conversions.
- Late March approach; after mid-May impersonation/access; late May probable request manipulation (p.1 and English narrative).

## Methods and limits

Joint government attribution, underlying evidence unreleased. Approximate event periods and qualified manipulation claim; no exact initial-access or detection clock and no supported threshold of compromised independent keys.
