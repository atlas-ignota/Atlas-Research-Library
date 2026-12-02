---
type: "source"
kind: "paper"
title: "O Single Sign-Off, Where Art Thou? An Empirical Analysis of Single Sign-On Account Hijacking and Session Management on the Web"
author: ["Ghasemisharif, Mohammad","Ramesh, Amrutha","Checkoway, Stephen","Kanich, Chris","Polakis, Jason"]
issued: 2018-08
publisher: "USENIX"
link: "https://www.usenix.org/conference/usenixsecurity18/presentation/ghasemisharif"
original: "https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-ghasemisharif_0.pdf"
identifiers: ["USENIX 217498","ISBN 978-1-939133-04-5"]
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and session survival"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# O Single Sign-Off, Where Art Thou? An Empirical Analysis of Single Sign-On Account Hijacking and Session Management on the Web

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-ghasemisharif_0.pdf.

## Who is behind it
University of Illinois Chicago security researchers; empirical auditors also advocating their own protocol.

## Facts

- Historical convenience-selected Facebook-SSO sample:29 web services and 66 popular iOS apps. Exact wording: "29 websites" (§ 4 Methodology, printed p.1480). As of 2018 study; original empirical study ^f1
- Of 95 RPs, ten offer some session management (line 414); 71 have no tested course of action to revoke attacker access. Exact wording: "any course of action" (§ 6 Results, printed p.1486). As of 2018 study; original empirical study ^f2

## Views

- Authors propose universal sign-off but explicitly leave implementation to future work (§ 7, p.1486). The design is not measured mitigation evidence. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The authors test account-recovery and session-management actions across websites and mobile applications using Facebook single sign-on. Their evaluation separates actions at the identity provider from actions at each relying service and reveals different access outcomes across endpoints of the same service. The checked findings illustrate why issuer logout, password change or permission withdrawal is insufficient evidence that every established downstream session has ended. The service sample is historical and selected, and the read sections do not provide a fixed observation horizon or repeated-trial distribution from which to derive a termination deadline. Universal sign-off is a proposed remedy, not an evaluated deployment. The study supplies empirical failure cases for revocation testing, without estimating current cloud or agent-workload prevalence.

## Key numbers

- 29 websites plus 66 iOS apps =95 relying parties (§ 4, p.1480). Ten offered session management;71 lacked a tested remedy for ending attacker access (§ 6, pp.1485–1486).

## Methods and limits
Selected services, not representative/current prevalence or agent/cloud-workload testing. § 6 reports neither a fixed post-action observation window nor repeated-trial counts; no latency bound follows. Proposed revocation excludes account-linking attacks (§ 7).
