---
type: source
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Amazon Web Services System and Organization Controls 3 Report: Security, Availability, Confidentiality, and Privacy, April 1, 2025 to March 31, 2026"
author: ["Amazon Web Services","Ernst \u0026 Young LLP"]
issued: "2026-05-29"
publisher: "Amazon Web Services"
link: "https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/whitepapers/compliance/AWS_SOC3_Report.pdf"
tier: 2
---

# AWS SOC 3 report (2026): media disposal and audit scope

**Provenance.** Official public report. Read management's assertion and relevant system description; visually read image-only auditor pp.2–3 and disposal p.51 because the PDF helper omitted the auditor text. Signed May 29, 2026; covers April 1, 2025–March 31, 2026. Companion operator page: [[AWS Data Center Controls - Physical security deployment claims]].

**Who is behind it.** AWS management supplies the assertion and system description; Ernst & Young LLP provides the independent assurance opinion. EY states independence requirements. A paid assurance engagement is stronger than vendor marketing, but its scope and reasonable-assurance limits still matter.

## Facts

- EY's opinion covers effectiveness during April 1, 2025–March 31, 2026 and provides "reasonable assurance" against applicable trust-services criteria (auditor opinion, PDF p.3). Signature is Ernst & Young LLP, May 29, 2026. Original audit opinion, visually verified. ^f1
- Management's description invokes NIST 800-88 and says production media stays under AWS control until it "has been securely decommissioned" (p.51, Data). Original operator control description within the report, visually checked; it does not explicitly say all media is physically destroyed onsite. ^f2
- EY expressly excludes an opinion on "performance or integrity" of AWS AI services (auditor report, p.3). Original scope limitation. This is not an audit of model-weight retirement or of particular weights disappearing. ^f3

## Views

- EY concludes relevant system controls were effective over the stated period, subject to inherent limitations (pp.2–3). It does not claim absolute prevention or that future periods remain effective. ^v1

## Summary

This public report identifies an actual independent auditor, opinion date and covered period. Its system description includes disposal custody and NIST-based sanitization. It therefore supplies more assurance context than a bare claim that a provider is audited.

However, the public SOC 3 report contains no disposal-specific sample size, device-level test results, exceptions table or destruction certificates. Readers cannot infer how many retired drives EY sampled or that each destruction was independently witnessed. Detailed audit work and the management control description are different evidential layers.

## Key numbers

- Covered period April 1, 2025–March 31, 2026; signature May 29, 2026.
- No public disposal sample count or measured recovered-data rate.

## Methods and limits

AICPA attestation/ISAE 3000 examination of management's assertion. Procedures include understanding, testing and evaluating controls, with their extent selected by auditor judgment. System/subservice/customer boundaries matter. Only relevant portions were read closely; no complete service-by-service audit review or nonpublic SOC 2 report was performed.
