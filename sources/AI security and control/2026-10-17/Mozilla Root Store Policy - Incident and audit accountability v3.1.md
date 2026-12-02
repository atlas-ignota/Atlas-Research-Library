---
type: "source"
kind: "standard"
title: "Mozilla Root Store Policy, version 3.1: incidents, audits and detailed controls reports"
author: ["Mozilla"]
issued: "2026-07-01"
publisher: "Mozilla"
link: "https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/policy/"
accessed: "2026-10-17"
license: "Public domain dedication in the document"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Mozilla Root Store Policy, version 3.1: incidents, audits and detailed controls reports

**Provenance.** Mozilla's binding root-store rules, followed from the CA incident page. Read sections 1.2, 2.4, 3.1–3.2 and relevant revocation/operational-accountability provisions; retained the whole policy for reference. The date above is the stated effective date. Companion explanation: [Ben Wilson, 2026-06-29](https://blog.mozilla.org/security/2026/06/29/improving-transparency-and-assurance-in-the-web-pki-mozilla-root-store-policy-v3-1/), read this session but not a separate work note.

**Who is behind it.** Mozilla controls inclusion of roots in its products. Its policy owners set requirements after public consultation; decisions may be appealed to the Firefox Technical Leadership Module Committee (§1.2). This is an operator's governing instrument and account of its own oversight, not an independent outcome study.

## Facts

- Reporting extends beyond misissuance: "the event is classified as an incident" whenever a CA fails a policy requirement (§2.4). The same section incorporates CCADB incident disclosure, maintenance and response duties. Original rule, effective 2026-07-01. ^f1
- Mozilla may require "a plan of action with milestones" and extra audits before the next annual audit (§2.4). Serious vulnerabilities/security incidents additionally require a secure Bugzilla report (§2.4.1); that route supplements public reporting. Original, effective 2026-07-01. ^f2
- Audit continuity is mandatory: "Successive period-of-time audits and auditor-provided annual key lifecycle management reports MUST be contiguous (no gaps)" (§3.1.3). Annual period audits apply from key generation until distrust; a point-in-time correction audit does not replace them. Original, effective 2026-07-01. ^f3
- Mozilla may demand another audit "at the CA operator's expense" and may require "a new auditor" when a submitted audit is inadequate (§3.1.4). WebTrust and ETSI are permitted schemes with distinct required audits (§3.1.2); their acceptance does not remove Mozilla's discretion. Original, effective 2026-07-01. ^f4
- The new detailed-controls requirement begins with "each annual audit period beginning on or after July 1, 2027" (§3.1.5.1). It covers TLS-enabled roots and supplements existing audit reports. This is a future implementation trigger, not evidence DCRs were operating in 2024. Original, effective 2026-07-01. ^f5
- A DCR "is not required to be publicly disclosed" (§3.1.5.3); the latest issued report must be available to Mozilla within 30 days of request. The report must specify control tests, their results, evidence, exclusions and conclusions (§3.1.5.2). Original, effective 2026-07-01. ^f6

## Views

- Mozilla says traditional WebTrust/ETSI opinions generally offer limited visibility into specific controls and testing; DCRs are intended to improve management and supervisory understanding (Wilson's companion announcement, “Introducing Detailed Controls Reports”). This is Mozilla's rationale, not a demonstrated reduction in failures. ^v1

## Summary

Mozilla ties continued root inclusion to public reporting and independent audit obligations, retaining discretion to require remediation milestones, additional audits, a replacement auditor and root-store action. The rules distinguish ordinary compliance incidents from security-sensitive disclosures and make the root operator accountable for subordinate issuance.

WebTrust and ETSI supply alternative audit routes with scheme-specific criteria and public attestation information. Continuous period coverage matters: a later point-in-time opinion can confirm a repair while leaving the historical assurance obligation intact. Version 3.1 adds a more detailed supervisory layer for audit periods starting from July 2027. DCRs must expose systems, boundaries, controls, testing and evidence to informed reviewers, but are confidential supervisory information rather than another public incident dataset. The new layer addresses an informational limit of public audit opinions; its efficacy remains unmeasured here.

## Key numbers

- At least annual, contiguous period audits (§3.1.3; f3).
- DCR applicability starts with audit periods beginning 2027-07-01; 30 days to furnish an existing DCR on request (§3.1.5; f5–f6).

## Methods and limits

Current normative text only. It does not establish the requirements in force during Symantec, Camerfirma or Entrust decisions, nor an audit false-negative rate. The new DCR instrument is not itself required to be public.
