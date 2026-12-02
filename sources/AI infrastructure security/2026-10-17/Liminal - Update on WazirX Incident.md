---
type: source
kind: post
title: "Update on WazirX Incident"
author: ["Liminal Custody"]
issued: 2024-07-19
publisher: "Liminal Custody"
link: "https://www.liminalcustody.com/blog/update-on-wazirx-incident/"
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

# Update on WazirX Incident

**Provenance.** Wallet provider’s competing transaction-sequence account, read in full. It expressly calls itself a condensed report excluding detailed screenshots and audit logs for security. Those underlying artifacts were not read.

**Who is behind it.** Liminal sold the affected wallet infrastructure and held one signing authority. It has a direct commercial/liability interest in locating compromise on WazirX devices. It infers device compromise from incoming mismatches and timings; the FAQ concedes initial signature acquisition needs further investigation. Its disclaimer disclaims completeness, reliability and legal fault determination.

## Facts

- Liminal describes "4 of 6 multisig", with five WazirX owners and "one HSM key from Liminal" (configuration paragraph). As of July 19, 2024; original provider account. This matches the exchange’s three-plus-one workflow, not a three-key theft. ^f1
- Its observed sequence begins "Jul 18, 2024 at 10:08 AM" (sequence introduction). As of July 19; original provider-log chronology, **timezone unstated**. This is not a dated initial intrusion or detection endpoint. ^f2
- In its reconstruction, "the signature was already exposed to the attackers" despite rejected GALA proposals; a later USDT approval exposed another signature, and the attacker reused them (Sequences #1/#3/#8/#14). As of July 19; provider analysis of its logs, not independently reproduced in this run. ^f3
- Liminal says it added final approval after receiving the customer signatures, while "the fields used to verify policies were using legit transaction details" (Sequence #14). As of July 19; original provider explanation of policy/signing mismatch. A provider signature does not by itself certify independent verification of transaction semantics. ^f4
- Key/credential actions labelled completed include "Rotating all active keys – Done" and "Rotating all DB credentials – Done"; code-path and infrastructure-log audits remained ongoing (Immediate Security Actions). As of July 19; provider self-report. These are infrastructure credentials, not proof all customer signer keys were replaced. ^f5

## Views

- Liminal attributes the origin to compromised WazirX devices, but its FAQ says initial access to the three signatures "remain unclear and will require a forensic investigation". Its strong causal assertions should be read with that qualification and the absent detailed audit material. ^v1

## Summary

Liminal’s account explains a route by which rejected or failed transactions can still contribute reusable approvals. It says two attempted GALA transfers yielded signatures on a malicious payload despite being rejected for mismatches. A later approval attempt yielded a third usable signature, and the final request reused the collected approvals while policy-check fields looked legitimate. Liminal then supplied its own HSM-backed signature.

This is a claim about accumulation and reuse of valid signatures, not evidence that attackers extracted the corresponding private keys. Liminal infers local-device compromise from the malformed incoming requests and rapid steps, but its FAQ still leaves the initial acquisition mechanism unresolved. The public condensed account lacks the screenshots and audit logs required to independently test that interpretation.

The report supplies the four-of-six configuration and a clock time without a timezone, so it cannot establish elapsed time from intrusion to theft or theft to detection. It reports infrastructure credential rotation and unused-token closure as complete, with code and access-log audits continuing. WazirX’s alternative supplier-compromise hypothesis and later device-forensic statement must remain separately attributed; neither party’s self-report resolves the disagreement.

## Key numbers

- Four-of-six; five customer owners and one provider HSM authority (configuration).
- Observed sequence start July 18 at 10:08 AM, no timezone (introduction).

## Methods and limits

Provider-log reconstruction, raw supporting audit material withheld. Causal attribution disputed by WazirX. No established initial-access date, exact detection latency or demonstrated private-key extraction. See [[WazirX - Key Insights and Learnings]].
