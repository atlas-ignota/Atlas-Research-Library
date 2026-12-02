---
type: source
kind: post
title: "Summary of the Harmony Horizon Bridge Incident"
author: ["Chan, Jack"]
issued: 2022-08-03
publisher: "Harmony"
link: "https://medium.com/harmony-one/summary-of-the-harmony-horizon-bridge-incident-f9bd87c0c68e"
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

# Summary of the Harmony Horizon Bridge Incident

**Provenance.** Harmony’s detailed postmortem, found through its official community forum. Medium edition by Jack Chan; identical forum crosspost at https://talk.harmony.one/t/summary-of-the-horizon-bridge-incident/20990 . Read the original author’s post, excluding replies as evidence.

**Who is behind it.** The affected bridge operator, explaining its own operational failures. It names Chainalysis and Anchain as retained forensic partners, but does not attach their technical reports. Several mechanism statements are framed as the team’s belief, and its later security programme is partly prospective.

## Facts

- The account says "at least two out of four private keys" were compromised (opening). As of August 3, 2022; original operator account. **Unresolved denominator discrepancy:** Elliptic p.5 says two-of-five, and Harmony’s June 25 response describes a postincident four-of-five threshold. Do not silently replace this report’s four with five. ^f1
- Transfers began "Jun-23-2022 11:06:46 AM +UTC" (opening). As of August 3; operator’s original on-chain chronology. This is theft start, not discovery time. ^f2
- The report dates a malware-installation attack "as recently as June 17th", a subgraph vulnerability discovery to June 18, and logs hinting at bridge review "as early as June 2nd" (chronology paragraph). As of August 3; original operator evidence with different confidence levels. None is demonstrated to be the sole first-access timestamp. ^f3
- The Bitcoin bridge was paused, its signers moved to new keys, and funds released for owners to reclaim, "effectively rendering the bridge offline" (response paragraph). As of August 3; original operator report. This concerns the initially unaffected Bitcoin bridge, not proof Horizon was restored. ^f4
- The new security team was reviewing SSO/MFA, VPN, separation and access traceability; "Some of these new security practices have been put in place" while work continued (Security Operations paragraph). As of August 3; original partial-deployment statement. ^f5

## Views

- Harmony believes phishing induced a developer to install malware, exposing chats and/or nonpublic infrastructure code and enabling server access needed for key operations (attack explanation). The explanation attributes all three stages to attackers, but the public post lacks an attached forensic chain proving every stage and says malware capabilities remain under investigation. ^v1

## Summary

Harmony describes a coordinated operational intrusion into the systems used for bridge-key operations, rather than a disclosed break of the bridge’s contract code or blockchain consensus. It believes a compromised developer laptop exposed operational knowledge or infrastructure code and helped attackers reach privileged servers. The report says at least two validator keys were compromised but gives a four-key denominator that conflicts with the widely cited two-of-five design. That conflict should remain visible alongside the investigator and immediate-response sources.

Its chronology contains three pre-theft observations: logs suggesting bridge review by June 2, a trojan-installation event as recently as June 17, and discovery of a potentially relevant internal-service vulnerability on June 18. The operator does not establish a precise initial-access-to-theft duration or explain whether every observation belongs to the same causal path. Theft begins at a precise UTC time on June 23; detection latency is not stated.

The response halted Horizon and separately paused, rekeyed and effectively retired the unaffected Bitcoin bridge. A security-operations team separated cloud access and began rolling out stronger identity, traceability and infrastructure practices. The disclosure distinguishes some completed controls from work still expected over the next quarter. It does not demonstrate that the programme was fully implemented or independently tested.

## Key numbers

- At least two of four keys in this text (opening), in conflict with the two-of-five investigator description.
- June 23, 11:06:46 UTC theft start; June 2/17/18 observations are not interchangeable start dates.

## Methods and limits

First-party technical narrative with retained investigators but no published full forensic report. Initial access, exact detection time, final key-custody topology and completed security rollout remain uncertain. See [[Harmony - Horizon Bridge Hack Rolling Updates]] and [[Elliptic - Harmony Horizon Bridge Hack Part 1]].
