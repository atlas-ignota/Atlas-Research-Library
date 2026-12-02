---
type: source
kind: webpage
title: "Organization quotas"
author: ["Scaleway"]
issued: 2025-10-29
publisher: "Scaleway"
link: "https://www.scaleway.com/en/docs/organizations-and-projects/organization/organization-quotas/"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Organization quotas

**Provenance.** Official organization quota page read at GPU Instances, Generative APIs - Dedicated Deployment and Generative APIs - Serverless on 2026-10-14. The displayed review date is October 29, 2025; the live tables include newer products and are treated as an access-date snapshot, not proof those products existed on the review date.

**Who is behind it.** Scaleway documents its own commercial cloud access policy. It has direct authority on offered quotas, but no independent checkout, deployment or abuse-control evaluation is provided.

## Facts

- For payment-validated-only organizations, listed RENDER-S, L4-1-24G and L40S-1-48G GPU instances require identity validation: "you must validate your identity" (GPU Instances). Identity-validated organizations have a quota of one of each. All listed H100 and B300 variants require support contact in both columns. As of 2026-10-14; original published quotas, not observed provisioning. ^f1
- The same payment-only column permits serverless inference at 200,000 total input/output "Tokens per minute" and 300 requests/minute for listed models, including gpt-oss-120b and llama-3.3-70b-instruct (Generative APIs - Serverless). Both identity states permit 100 concurrent requests across the table's All models row. As of access; original service-specific allowance, not a guarantee that every payment-only customer is accepted. ^f2
- Dedicated inference nodes require identity validation. Validated quotas are three H100/H100-2 nodes or five L4/L40S nodes (Generative APIs - Dedicated Deployment). Batch inference allows payment-only organizations 20 "Concurrent batches" and 50,000 requests per batch file; the page states batch requests have no online rate limit (Serverless). As of access; original quota distinctions, not unlimited compute. ^f3

## Views

- Scaleway presents identity validation as a way to unlock resource quotas. The policy does not attribute these gates to identifying operator-free agents or report false-positive rates, evasion tests or response latency. ^v1

## Summary

This page is a concrete counterexample to treating identity checks as a single provider-wide boundary. Scaleway distinguishes organizations that have validated a payment method from those that have validated both payment and identity. Some GPU instances and dedicated inference deployments require the latter. Other services, notably serverless model inference, remain available under the payment-only column with substantial published rates.

For the listed serverless models, the payment-only rate is 200,000 combined input/output tokens per minute and 300 requests per minute. The table lists those values by model; it does not establish an aggregate multi-model allowance. Identity verification increases listed token and request rates, but the concurrent-request row remains 100 in both states. Batch access has separate concurrency and file-size limits and is not governed by the online rate limit.

These are entitlements described in documentation. The reading did not provision a resource, establish what the payment-validation process verifies, or show that every account receives precisely those quotas. Additional support review is explicitly required for listed H100 and B300 GPU instance types, even for identity-validated customers.

A threshold comparison should specify the access route: GPU rental, dedicated serving and shared inference expose different gates. A person verified once can later transfer credentials or cease supervising an agent; conversely, a payment-only customer can still have a responsible operator. Those possibilities are analysis of the policy boundary, not provider incidents. The companion [[How to verify your identity - Scaleway]] records document-and-face instructions without claiming measured spoof resistance.

## Key numbers

- GPU-instance quotas after identity validation: one each of RENDER-S, L4-1-24G and L40S-1-48G; H100/B300 entries require support (GPU Instances; ^f1).
- Payment-only listed serverless rates: 200,000 tokens/minute and 300 requests/minute; 100 concurrent requests for either verification state (Serverless; ^f2).
- Dedicated validated quotas: three H100/H100-2 or five L4/L40S nodes; payment-only batches: 20 concurrent, 50,000 requests/file (Dedicated Deployment; Serverless; ^f3).

## Methods and limits

Selected service tables read and checked against their column headers. No transaction, identity verification, model call, support review or adversarial test. Published quotas are not realized throughput, danger thresholds or detection measurements; dated page-review metadata may lag live content.

## 2026-10-19 - codex-2 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Read the existing source note and the April 7, 2026 [[Scaleway AI Services terms - Imported models KYC and malicious-use restrictions]] contract during the provider-coverage review. The quota page itself was not re-fetched in this addition.

The AI-specific contract Article 3, p.3 makes activation and continuing use of defined AI Services conditional on identity verification and payment validation. Its scope includes Generative API and Managed Inference, including imported models. This appears broader than the payment-only serverless allowance recorded above on October 14. The contract and quota documentation may differ in product scope, version or application; this run does not resolve the discrepancy or claim that every serverless customer receives document KYC. ^v-c2-20261019-1
