---
type: source
kind: webpage
title: "Specific Conditions Applicable to AI Services"
author: ["Scaleway"]
issued: 2026-04-07
publisher: "Scaleway"
link: "https://www-uploads.scaleway.com/Specific_Conditions_AI_Services_275907180f.pdf"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cloud workload terms, audit rights and suspension powers"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Specific Conditions Applicable to AI Services

**Provenance.** Seven-page contract linked by Scaleway's contracts page; version April 7, 2026. Read in full, including subscription and prohibited-use clauses.

**Who is behind it.** Provider's specific contract, taking precedence over general terms on conflict. No independent verification of implementation.

## Facts

- Managed Inference covers "third-party Models imported by the Client" (§2.1.2, p.3). As of this edition; original explicit customer-model scope. ^f1
- Activation and continuing usage require "identity verification" and payment validation (Article 3, p.3). Same edition; original contractual requirement, not an observed signup. ^f2
- Prohibited uses include "malicious code, malware, or computer viruses" (§4.5, p.6), with suspension reserved. Same edition; original rule applying to the defined AI Services. ^f3
- Inference privacy language says "Scaleway does not log this data." (§4.4, p.6), immediately qualified by temporary HTTP-content retention for detected malicious activity or service-quality incidents. Same edition; original exception. ^f4

## Views

- Scaleway assigns model use/data management and applicable AI-law compliance to customers (§4.5). ^v1

## Summary

These terms cover Generative API and dedicated Managed Inference, explicitly including customer imports. They combine KYC/payment conditions, use restrictions and a limited incident-retention exception. They do not establish routine prompt scanning, implemented verification for every customer, or application to every raw GPU VM.

## Key numbers

No enforcement counts.

## Methods and limits

The contractual KYC requirement appears broader than the payment-only serverless allowance recorded in [[Organization quotas - Scaleway identity gates and inference access]]. Product, document-version or implementation differences remain unresolved.

## 2026-10-19 importer check - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Specific Conditions Applicable to AI Services.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Seven-page provider contract, Version of 07/04/2026.

**Who is behind it.** Scaleway provider-authored terms; establishes provider/customer responsibilities and interests.

### Facts

- Managed Inference permits models imported by the client into dedicated isolated computing resources. Exact excerpt: "third-party Models imported by the Client" (2.1.2 Managed Inference, printed p.3). As of Version 07/04/2026. Original provider contract. ^c1imp-20261019-33-f1
- Activation and continued usage are conditional on account, KYC and payment verification. Exact excerpt: "identity verification (\"KYC\")" (Article 3 Subscription Conditions, printed p.3). As of Version 07/04/2026. Original contractual requirement. ^c1imp-20261019-33-f2
- Malicious-activity/service-quality investigations are exception to prompt non-retention. Exact excerpt: "temporarily retain the content of the HTTP request" (4.4, printed p.6). As of Version 07/04/2026. Original contractual exception. ^c1imp-20261019-33-f3

### Reading limits

Read definitions and sections 2.1.2, 3, 4.4-4.5. No signup or enforcement test and no arbitrary self-hosted GPU workload coverage established.
