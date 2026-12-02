---
type: "source"
kind: "webpage"
title: "[Post-Mortem] VMmanager Security Incident"
author:
  - "Senko Digital"
issued: "2026-10-19"
publisher: "Senko Digital"
link: "https://senkostatus.com/history/inci_EhaD8uWavIoVCE"
accessed: "2026-11-05"
tier: 2
areas:
  - "Cyber and infrastructure resilience"
  - "AI infrastructure security"
topics: ["Provider credential incidents and residual access"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# [Post-Mortem] VMmanager Security Incident

## Provenance
Complete first-party status post read from Senko Digital's incident page, discovered through the Escher draft. Dates and claims are the operator's account; underlying logs and hosts were not inspected. The draft's repeated block IDs were replaced with unique IDs.

## Who is behind it
Senko Digital operates the affected hosting service. Its direct access to incident records makes this a primary account, but it has a reputational interest in reassuring customers. Statements of no evidence and clean audit results are bounded by its investigation.

## Facts
- Senko says the October 12 compromise created "two administrator-level API tokens, both valid until 2036" (October 12 - initial compromise). Original operator account, published October 19, 2026. ^f1
- On October 14, Senko says it "preserved the tokens as evidence and revoked them" and restricted public VMmanager access a few minutes later (October 14 - detection and containment). Original account; revocation and panel restriction are separate actions. ^f2
- On October 17, Senko says it replaced the management SSH key "on all 94 cluster nodes" (October 17 - infrastructure-wide audit). Original account, not independently tested. ^f3
- Senko subsequently prepared an internet-isolated new installation, reviewed the backup, and "cleared all existing access keys and sessions" (same section). The narrative does not give a separate completion date for this rebuild. Original account as published October 19. ^f4
- It reopened the public panel for "approximately 5.5 hours" on October 17 and reports no signs of renewed unauthorized access during that period (same section). Its Current status section nevertheless says the public panel remains unavailable indefinitely. Original, separate service-status endpoints. ^f5

## Views
- Senko concludes the attack was contained to its management platform and did not reach cluster nodes or customer VMs (Conclusion). The reasoning is its recovered records and infrastructure audit; the note treats this as the operator's conclusion, not independent proof of eradication. Payloads seen at other providers are not evidence they executed at Senko. ^v1

## Summary
Senko describes an exploitation chain against VMmanager that produced long-lived administrator tokens, followed by discovery, token revocation, restriction of public management access, infrastructure auditing and credential changes. It dates initial compromise to October 12, detection and containment to October 14, and replacement of the management SSH key across 94 nodes to October 17. It also describes preparing a new isolated installation and clearing access keys and sessions, without independently dating every rebuild step.

The account separates service operation from management-panel availability. Senko says customer virtual servers continued operating while the public panel remained restricted. A temporary reopening lasting approximately 5.5 hours is not its final availability endpoint. Likewise, malicious components recovered at other providers informed Senko's search but were not reported as having executed on its own cluster.

The source is useful operational evidence about revoking several kinds of authority and rebuilding a management plane. It does not provide the logs, rejection tests or independent closure checks needed to establish comprehensive eradication or safe re-exposure.

## Key numbers
- Two administrator tokens valid until 2036; 94 cluster nodes in the October 17 SSH-key change; approximately 5.5-hour temporary panel reopening (dated sections above).

## Methods and limits
First-party retrospective, read in full; no host, log, backup, credential-rejection or customer workload testing. No separately stated rebuild-completion date.
