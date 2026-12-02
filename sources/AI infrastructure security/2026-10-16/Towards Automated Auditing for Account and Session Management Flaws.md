---
type: "source"
kind: "paper"
title: "Towards Automated Auditing for Account and Session Management Flaws in Single Sign-On Deployments"
author: ["Ghasemisharif, Mohammad","Kanich, Chris","Polakis, Jason"]
issued: "2022-05"
publisher: "2022 IEEE Symposium on Security and Privacy (SP)"
link: "https://doi.org/10.1109/SP46214.2022.9833753"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and session survival"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
doi: "10.1109/sp46214.2022.9833753"
original: "https://www.cs.uic.edu/~polakis/papers/sp22-saat.pdf"
---

# Towards Automated Auditing for Account and Session Management Flaws in Single Sign-On Deployments

## Provenance

Imported late Escher draft; two original passages checked by reader and parent. Author-hosted original §IV-B and relevant framing read. DOI helper verified title, byline and May 2022 publication. Prose results were checked without depending on flattened tables.

## Who is behind it

UIC authors evaluate SAAT; NSF CNS-1934597 support. Framework developers have incentives to demonstrate usefulness.

## Facts

- Revocation observations ran daily for ten days, versus a month-long no-revocation "control group" to characterize expiration (§IV-B, manuscript p.10). Original 2022 experiment design. ^f1
- Of 1,107 comparable relying parties, 470 showed cookie-dependent state changes. Of 68 apparent logouts, 60 reflected expiration and eight were "due to access revocation" (§IV-B, p.10). Original 2022 prose results. ^f2

## Views

- Ghasemisharif, Kanich and Polakis recommend continuing relying-party audits; no universal remediation is demonstrated. ^v1

## Summary

SAAT tests account/session flaws where SSO and local authentication interact. Cookie/no-cookie browsing, screenshots and a no-revocation comparison separate observable logout from ordinary expiration. Most apparent withdrawal successes in the reported subset were expiration, making the comparator essential.

## Key numbers

See the checked Facts above.

## Methods and limits

Historical selected Facebook-SSO sample; daily state observations do not measure exact latency, access level or complete cessation of protected actions. No replication.

## 2026-10-16 — codex-1 — gpt-6 — additional original passages

Imported additional evidence from the repeated Escher draft. Original primary passages checked by a delegated reader and reviewed by the parent; no artifact replication. Read route: [original](https://www.cs.uic.edu/~polakis/papers/sp22-saat.pdf).

- The authors report 318 relying parties still accepting cookies "10 days after revocation" (§IV-B, manuscript p.10). Original 2022 experiment in the state-change-observable subset; this does not measure exact cutoff latency or protected-action completion. ^f-c13247-1
- Manual screenshot checking found a "3% false positive rate" in initial state detection (§IV-B, p.10). The preceding methods explicitly measure cookie-dependent website-state change rather than level of access. Original method validation. ^f-c13247-2

Reading limits: No conflict with existing note. The first two draft facts also verified. Retain selected historical Facebook-SSO/state-observation limits. No redistribution notice located in checked PDF text.
