---
type: "source"
kind: "post"
title: "Security Notice: NVIDIA Response to Security Incident - March 2022"
author: ["NVIDIA"]
issued: "2022-03-01"
publisher: "NVIDIA Support"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5333"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security Notice: NVIDIA Response to Security Incident - March 2022

## Provenance

Original NVIDIA notice; read March 1 statement and March 8 certificate update. Found through targeted theft-response searches. The later VirusTotal study is recorded separately as [[Deception at scale - Post-leak NVIDIA certificate reuse]].

## Who is behind it

NVIDIA reports its own compromise and recommends trusted downloads. It has direct investigation access and strong commercial/reputational incentives; its expired-certificate language is not a measurement of relying-client enforcement.

## Facts

- NVIDIA became aware of the incident "On February 23, 2022" and published the notice March 1 (March 1 section). It reports hardening, outside responders and law-enforcement notification without exact times for those actions. Original operator account; as of March 8, 2022. ^f1

- The threat actor took passwords and proprietary information and began leaking it; "All employees have been required to change their passwords" (March 1 section). This is a requirement, not measured completion for every employee. Original operator report; as of March 8, 2022. ^f2

- The March 8 update states the two reported leaked certificates "are expired" and lists expiry dates September 1, 2014 and July 26, 2018. It does not give a revocation or replacement date. Original certificate metadata and notice; as of March 8, 2022. ^f3

## Views

NVIDIA recommends using its trusted distribution sources and not trusting expired certificates. These are defensive recommendations; they do not establish how contemporary Windows installations actually validated the leaked signatures. ^v1

## Summary

NVIDIA’s public timeline dates awareness to February 23 and its initial notice to March 1, a six-calendar-day interval. The notice describes response measures and password-change requirements but does not date completion. A March 8 update specifically addresses the two reported leaked signing certificates by publishing their metadata and emphasizing that both had already expired.

That framing leaves an important evidence gap. Expiration, revocation, removal of trusted historical signatures and replacement deployment are separate actions. The notice supplies no revocation-publication date or client test, so it cannot establish that the stolen signing material had become harmless. The later VirusTotal report observes continued submission of malware signed with the stolen identities, but likewise does not prove successful execution on receiving machines.

The transfer to stolen weights is chiefly a warning about outcome definitions. Discovery, a password-change requirement and a statement about the copied artifact’s nominal status are insufficient to establish reduced attacker capability. An exercise needs observable tests at the relevant downstream boundary.

## Key numbers

- February 23 awareness→March 1 notice: six calendar days (f1).

- Two certificates expired in 2014 and 2018; update March 8, 2022. No measured replacement or full-enforcement interval (f3).

## Methods and limits

First-party notice, no theft date or completed credential-rotation timestamp. Do not infer code-signing rejection merely from certificate expiration.
