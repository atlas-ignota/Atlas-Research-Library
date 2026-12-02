---
type: source
kind: post
title: "Back to Building: Ronin Security Breach Postmortem"
author: ["Ronin Network"]
issued: 2022-04-27
publisher: "Ronin Network"
link: "https://blog.roninchain.com/p/back-to-building-ronin-security-breach"
archived: "https://web.archive.org/web/20230528185249/https://blog.roninchain.com/p/back-to-building-ronin-security-breach"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Back to Building: Ronin Security Breach Postmortem

**Provenance.** Corporate postmortem recovered from an existing Wayback capture after live Ronin routes failed. Same work in Spanish: https://ronines.substack.com/p/de-regreso-a-la-construccion-postmortem . English original read in full; bibliography from its byline/date.

**Who is behind it.** Ronin/Sky Mavis operated the affected bridge and four validators. It cites retained forensic firms CrowdStrike and Polaris Infosec but does not release their reports here. Its claim to be a security gold standard is promotional; the source combines incident explanation, implemented measures and a future roadmap.

## Facts

- The attacker obtained "five of the nine validator private keys"—four Sky Mavis validators and one Axie DAO validator (Timeline). As of April 27, 2022; original operator report. Its more detailed mechanism describes obtaining the DAO’s signature through delegated RPC access, so distinguish usable signing authority from proof every key was extracted. ^f1
- Entry followed employee compromise: "one employee was compromised" and access was leveraged to penetrate IT infrastructure and validator nodes (Attack details). As of April 27; original report in a spear-phishing context. It does not establish a willing insider or date the employee’s first compromise. ^f2
- Temporary delegation survived its purpose: "the allowlist access was not revoked" after the free-transaction arrangement ended in December 2021 (Attack details). The arrangement began in November. As of April 27; original operator account. Those months date authorization, not attacker dwell time. ^f3
- Theft "occurred on March 23rd 2022" and was "discovered on March 29th" (Timeline). As of April 27; original incident account, implying approximately six days between theft and discovery. Exact times are not given. ^f4
- Detection was delayed because "We didn’t have a proper tracking system for monitoring large outflows" (Timeline). As of April 27; operator’s original explanation. ^f5
- Validator expansion had reached "11" from nine; the next-three-month "target is 21 validator nodes" (Security Roadmap). As of April 27; first is a reported completed change, second a plan. ^f6

## Views

- Ronin presents extra validators, employee training/work-only devices, comprehensive audits, zero-trust controls and a bounty as a security roadmap. It does not supply an independent test that those measures prevent recurrence, and certification and further expansion are prospective. ^v1

## Summary

The postmortem makes clear that nominal organizational separation did not produce five independent compromise barriers. Four validator authorities sat inside Sky Mavis. A stale permission through its gas-free RPC allowed the same compromised environment to obtain the Axie DAO signature, reaching the five-of-nine threshold. Although the overview calls this control of five private keys, the detailed description of the fifth authority is delegated signing access. The published account does not show extraction of the DAO’s key material.

The attacker entered through one compromised employee and traversed company infrastructure; the report gives no timestamp for that initial compromise. The observed theft on March 23 was discovered only on March 29, and the company explicitly attributes the delay to inadequate monitoring of large bridge outflows. Initial access, theft and discovery therefore remain separate clocks.

The company reports an increase to eleven validators and engagement of incident responders, while describing further validator expansion, training, device controls, audits and architectural redesign as ongoing or planned. Reopening was still prospective at publication. The June 28 reopening source is needed to establish later implemented circuit breakers and governance separation.

## Key numbers

- Five of nine authorities; four at Sky Mavis and one at Axie DAO (Timeline / Attack details).
- March 23 theft, March 29 discovery; approximately six days calculated from dates (Timeline).
- Nine to eleven validators completed; twenty-one targeted (Security Roadmap).

## Methods and limits

First-party account informed by retained responders; no public underlying host-forensic report here. No initial-access date, voluntary-insider finding or demonstrated independence of the future validators. See [[Ronin - Community Alert Validators Compromised]] and [[Ronin - The Bridge Is Open June 2022]].
