---
type: "source"
kind: "post"
title: "When MFA isn't actually MFA"
author: ["Kodesh, Snir"]
issued: "2023-09-13"
publisher: "Retool"
link: "https://retool.com/blog/mfa-isnt-mfa"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Compromised incident-response channels and identity trust"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# When MFA isn't actually MFA

**Provenance.** First-party incident account, found through incident searches; read the complete article using fetch-source. Working extraction: downloads/1251e6b845f43b9f.txt.

**Who is behind it.** A Retool author explaining the company's own breach. The account emphasizes Google Authenticator synchronization and promotes self-hosted Retool; independent forensic findings and audio are not published.

**As-of basis.** Unless an observation date is specified, the following describes the source as published or reaffirmed on 2023-09-13.

## Facts

- Retool dates the attack to August 27, 2023: "we fell victim to a spear phishing attack" (What happened). Its original account describes phishing followed by a call impersonating IT; the employee disclosed another MFA code. Retool calls the voice a deepfake without disclosing verification. ^f1
- The call supplied the decisive token: "add their own personal device" (What happened). As of September 13, 2023, Retool says this enabled Okta MFA, a Google session, synchronized OTP access, VPN and internal administration. ^f2
- Retool reports "reverting the 27 account takeovers" (What happened), after August 29 notification; affected cloud accounts were in cryptocurrency. No attempted-call denominator is supplied. ^f3

## Views

- Retool recommends FIDO2 keys and human approval for important actions (Sharing our lessons), while acknowledging humans can also be manipulated. It gives no comparative control-effect estimate. ^v1

## Summary

A successful call-induced disclosure compounded an earlier phishing login. This was an attacker posing as support to an employee, rather than an employee impersonator calling a help desk. The code enabled device enrollment and access to other authenticators; multiple OTP gates shared a compromise path. Retool reports restoring accounts and no affected on-premise or managed accounts.

## Methods and limits

Company retrospective, not an independently published investigation. Twenty-seven affected customer accounts are an impact count, not a vishing success rate. Suspicion during the call did not prevent disclosure.
