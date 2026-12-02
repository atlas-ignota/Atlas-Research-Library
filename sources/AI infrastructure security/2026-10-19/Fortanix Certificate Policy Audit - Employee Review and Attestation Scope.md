---
type: "source"
kind: "report"
title: "Fortanix Certificate Policy Audit Report"
author: ["Tange, Koen","Fortanix, Inc."]
issued: "2026-01-21"
publisher: "Fortanix, Inc."
link: "https://cdn.aglty.io/fortanix/trust-center/audit-report.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fortanix Certificate Policy Audit Report

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Fortanix Certificate Policy Audit - Employee Review and Attestation Scope.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Version 1.0, 2026/01/21; five PDF pages, internal page numbering 1–4 after cover.

**Who is behind it.** Koen Tange signs as Qualified Auditor; expressly Fortanix-employed. Report says he was only involved as auditor in certificate/policy/process creation and independently verified controls. Vendor publishes opinion about its own attestation/provisioning infrastructure.

## Facts

- The auditor is a Fortanix employee; report describes role separation rather than external organizational independence. Exact excerpt: "The auditor is employed at Fortanix." (Auditor background, printed p.1 / PDF p.2). As of 2026-01-21. Original signed audit report describes its own auditor. ^f1
- Assessment period was February 3, 2025–January 21, 2026 for the listed CAs. Exact excerpt: "period 2025/02/03 to 2026/01/21 for the CAs listed in Appendix B" (Audit Period, printed p.1 / PDF p.2). As of 2025-02-03/2026-01-21. Original auditor statement of assessment window. ^f2

## Views

- Koen Tange gives a qualified policy-compliance opinion for listed certificate authorities. The stated reviewer is a Fortanix employee, so role separation should not be described as external organizational independence. ^v1

## Summary

The short report assesses specified certificate-authority controls over a historical interval. Its explicit employee-auditor disclosure is essential to interpreting the assurance claim. The report says the reviewer separately verified controls, but provides no detailed sampled-event counts, measured recovery results or remediation retests. The listed CA-certificate issuance entries must also not be generalized into a claim of no downstream certificate issuance. This import read the complete extracted report but did not newly verify secondary appendix table alignment, live certificates, referenced policies or present infrastructure. The source can establish the vendor’s published historical assurance opinion and stated scope, not current independent certification or measured resistance to model theft. The audit window and the policy-version dates are distinct concepts.

## Key numbers

- Assessment period was February 3, 2025–January 21, 2026 for the listed CAs. (see [[#^f2]]).

## Methods and limits

Complete five-page extracted PDF read; no referenced policy, live certificate, current infrastructure, logs or operational testing inspected.

## Source and versions

- https://cdn.aglty.io/fortanix/trust-center/audit-report.pdf
