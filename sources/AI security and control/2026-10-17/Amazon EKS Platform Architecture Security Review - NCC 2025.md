---
type: source
kind: report
title: "Amazon Elastic Kubernetes Service Platform Architecture Security Review"
author: ["Natesan, Divya","Leadbeater, Jonathan"]
issued: 2025-11-10
publisher: "NCC Group"
link: "https://www.nccgroup.com/media/4g3cqarp/ncc_group_amazonwebservices_e023797_report_2025-11-10_v10.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Institutional design for meaningful human oversight"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Amazon Elastic Kubernetes Service Platform Architecture Security Review

**Provenance.** Version 1.0 of a commissioned EKS architecture assessment, found through AWS’s November 12, 2025 announcement by a parallel reader; report’s relevant claims, scope and limitations checked against downloaded text. Full text is unavailable for library reproduction: the cover says it “cannot be copied” in full or in part without NCC Group permission. Only brief quotations and an original summary are recorded.

**Who is behind it.** NCC Group security reviewers Divya Natesan and Jonathan Leadbeater, commissioned by AWS. Separate assessment organization with vendor-paid scope. Interviews, internal documents and screensharing support conclusions; the assessor expressly limits assurance to the presented design.

## Facts

- The reviewed design includes “No emergency procedures that bypass standard access controls” (PDF p.5, Design Goals Evaluation). As of the 2025 review; NCC’s own assessment of AWS’s presented architecture, not an observed zero-use rate. ^f1
- Claim 4 says administrative API changes “require Multi-Party Review and Approval”; NCC marks the architectural claim supported (PDF p.9). Same edition; original commissioned assessment, restricted by the stated exclusions on detailed pipeline review. ^f2
- NCC cannot attest that the “implementation matches the design” (PDF p.3, Limitations). Same edition; original statement of evidential limits. Active hands-on testing and detailed CI/CD review are excluded on pp.4–5, along with code implementing allowlisted command/argument validation. ^f3
- The engagement lasted “six calendar weeks” and assessed eight enumerated AWS design claims (PDF pp.2–3, Executive Summary). As of the 2025 review; original scope description, not a sample of operator actions. ^f4

## Views

- NCC considers the architecture supportive of AWS’s eight asserted data-security claims, including constrained operator APIs and trusted deployment paths. Its reasoning is based on the documented separation and limited administrative surface; it does not purport to establish tested implementation fidelity, future security or operational exception frequency (Executive Summary; Claims). ^v1

## Summary

AWS engaged NCC Group to examine whether EKS’s architecture supports claims about preventing AWS operators from accessing customer content. The report describes a constrained administrative path, logging, encryption and deployment through a trusted pipeline. It supports a multi-party approval requirement for modifications to administrative APIs and says the design provides no emergency procedure that bypasses standard access controls.

This is useful evidence beyond the provider’s own whitepaper, but its scope remains narrow. The review relies on AWS staff attestations, documents and demonstrations. It excludes active technical tests, a detailed CI/CD assessment and the input-validation code enforcing allowlisted operations. Customer-content protections also do not encompass all management metadata or arbitrary machine-service credentials. The report supplies no operational access population or bypass count. Its no-emergency-bypass statement is an architecture property assessed in that scope, not a measured frequency or proof that implementation and practice are flawless.

## Key numbers

- Eight AWS design claims, assessed during a six-calendar-week engagement (PDF pp.2–3; ^f4). Neither figure counts operator accesses.

## Methods and limits

Architecture-level commissioned review; limits stated above. No library full text because of the report’s express reproduction restriction. Public availability of the PDF does not remove that notice.
