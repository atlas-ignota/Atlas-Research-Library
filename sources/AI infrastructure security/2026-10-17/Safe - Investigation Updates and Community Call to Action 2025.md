---
type: source
kind: post
title: "Investigation Updates and Community Call to Action"
author: ["Safe{Wallet}"]
issued: 2025-03-06
publisher: "Safe.eth on X"
link: "https://x.com/safe/article/1897663514975649938"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Credential revocation and session survival"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Investigation Updates and Community Call to Action

**Provenance.** Wallet provider’s public March 6 update, with preliminary findings and page images from its retained investigator Mandiant. Found through Sygnia’s references. Read the article and visually inspected all four embedded images; the underlying complete Mandiant report was not obtained. Image timeline rows checked directly, not inferred from PDF extraction.

**Who is behind it.** Safe was the compromised service provider; Mandiant is Google Cloud’s incident-response business, hired to investigate Safe’s environment. Safe has a strong interest in distinguishing its contract code from compromised delivery infrastructure. Its remediation claims are self-reported, not an independent post-remediation penetration test.

## Facts

- The compromise involved "the hijacking of AWS session tokens to bypass multi-factor authentication" (Summary). As of March 6, 2025; Safe reporting Mandiant’s original investigation. One developer’s laptop was compromised; this does not establish acquisition of Bybit’s signer keys. ^f1
- The published timeline dates "Developer1 compromised" to February 4, 08:55:45 UTC and "Attacker first accessed Safe{Wallet} AWS environment" to February 5, 08:36:51 UTC (Mandiant p.3 image). As of March 6; original investigator chronology. These are identified events, not proof no earlier access occurred. ^f2
- The same table separately dates "Bybit exploit transaction" to February 21, 14:13:35 and "Bybit heist transaction" to 14:16:11 UTC (p.3 image). As of March 6; Mandiant chronology. The developer-compromise-to-exploit interval is about 17 days, calculated from these rows; detection time is absent. ^f3
- A February 19, 15:29:25 row says "Wayback Machine snapshot with malicious JS code inserted to Safe{Wallet} website" (p.3 image). As of March 6; archive observation. This is a snapshot time, not a verified exact insertion time. ^f4
- MFA reauthentication applied "every 12 hours"; the attacker "hijacked active AWS user session tokens" (Mandiant p.2 image). As of March 6; original investigation. The image says the own-MFA-device registration attempt failed and attributes likely token extraction to workstation malware. ^f5
- Safe reports "Requiring multiple peer reviews before introducing changes to production" among its preincident safeguards (security-program list). As of March 6; original provider statement. The control’s presence is not evidence all delivered production resources passed that workflow. ^f6
- Reported recovery includes "rotation of all credentials" and "provisioning new developer machines" (Systems Were Restored). As of March 6; Safe’s original remediation claim. It also reports reset/redeployment, increased logging, restricting external transaction-service access, clearing pending transactions and transaction detection for master-copy upgrades. ^f7
- Safe added a tool "to independently verify Transaction hashes" and "Temporarily disabled native hardware wallet support" (UI Enhancements / temporary disablement). As of March 6; original provider report. It retained access through WalletConnect and described IPFS hosting as future work. ^f8

## Views

- Safe says effective signing depends on whether "the user can understand what they are signing" (A Call to Action). It treats better transaction interpretation and user-interface tooling as an industry problem. No measured reduction in future compromise is provided. ^v1

## Summary

Safe’s update supplies the provider-side chronology missing from the first Bybit-host report. Mandiant’s published timeline starts with a compromised developer workstation on February 4, first malicious cloud access on February 5, and activity continuing through the February 21 exploit. A separate table row identifies the later heist transaction, preventing approval, code cleanup and asset transfer from collapsing into a single timestamp. The malicious JavaScript was visible in a February 19 archive snapshot; that observation does not itself identify when the code was first planted.

The attack used active AWS sessions despite periodic MFA reauthentication and an unsuccessful attempt to enroll a new MFA device. Safe states that peer review, restricted privileged access, audits, monitoring and transaction detection were already present. The public record does not fully explain how those production controls were bypassed or independently demonstrate the completeness of eradication. Safe describes infrastructure and credential resets, replacement development devices, tighter service access, stronger upgrade detection and independent transaction-hash verification. These are concrete reported changes, rather than evidence that simply adding more signers would have stopped the compromise.

## Key numbers

- February 4 first identified workstation compromise; February 5 first AWS access; February 21 exploit and heist (published p.3 timeline).
- Twelve-hour MFA reauthentication (published p.2); about 17 days from recorded workstation compromise to exploit, calculated from p.3.

## Methods and limits

Provider disclosure of retained-investigator findings; selected report pages, not complete forensic evidence. Exact theft-detection latency and number of Bybit owners are not stated. Safe acknowledges deleted malware/Bash history and ongoing investigation. See [[Bybit Interim Investigation Report - Sygnia February 2025]] and [[NCC - In-Depth Technical Analysis of the Bybit Hack]].
