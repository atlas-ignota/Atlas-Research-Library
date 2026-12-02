---
type: source
kind: post
title: "Microsoft’s guidance to help mitigate Kerberoasting"
author: ["Weston, David"]
issued: 2024-10-11
publisher: "Microsoft Security Blog"
link: "https://www.microsoft.com/en-us/security/blog/2024/10/11/microsofts-guidance-to-help-mitigate-kerberoasting/"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Microsoft’s guidance to help mitigate Kerberoasting

**Provenance.** Vendor guidance named in Wyden's letter; read directly, including attack explanation and prevention. The page is dated October 11, 2024; author/title verified on the page.

**Who is behind it.** Microsoft security executive writing product guidance. Useful admission and engineering explanation, with incentives to emphasize available mitigations and platform improvements.

## Facts
- The post acknowledges "RC4 is currently enabled by default" (§What is Kerberoasting). As of its October 2024 account; original vendor statement. It distinguishes enabling the algorithm from preferential negotiation. ^f1
- It says "we intend to disable RC4 encryption by default" in a future Windows 11 24H2/Windows Server 2025 update (§prevention). Original intention, with no deadline in that passage. ^f2
- It recommends "at least a 14-character minimum password" for manually managed service accounts (§prevention). Original recommendation, not a demonstrated default enforcement. ^f3

## Views
- Microsoft recommends managed service accounts, stronger passwords and AES; it cautions that AES does not eliminate brute-force attacks on weak passwords. This is technical advice, not an estimate of risk reduction at Ascension. ^v1

## Summary
The primary text confirms an acknowledged enabled-by-default legacy algorithm and an intended future change. It qualifies the broader claim that changing the cipher alone prevents Kerberoasting. Its product scope and absence of a dated deadline matter when comparing the later complaint and 2026 rollout.

## Key numbers
- Fourteen characters is the recommended manual minimum (f3), not a measured cracking threshold.

## Methods and limits
No historical page snapshot or end-user communications audit was performed. Compare the actual 2026 KDC support document before describing the promise as still wholly unimplemented.
