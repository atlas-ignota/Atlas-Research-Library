---
type: source
kind: post
title: "Amazon Bedrock launches with Claude 3.5 Sonnet in the AWS Top Secret cloud"
author: ["Pasqual, Jeff"]
issued: 2025-01-13
publisher: "AWS Public Sector Blog"
link: "https://aws.amazon.com/blogs/publicsector/amazon-bedrock-launches-with-claude-3-5-sonnet-in-the-aws-top-secret-cloud/"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Amazon Bedrock launches with Claude 3.5 Sonnet in the AWS Top Secret cloud

**Provenance.** Read launch, availability and security sections of AWS's original announcement.

**Who is behind it.** Pasqual leads AWS national-security emerging-technology specialists. This is vendor promotion of its own service and authorization.

## Facts
- Bedrock was generally available in AWS Top Secret with Anthropic's upgraded Claude 3.5 Sonnet and Titan embeddings; "Both models are accessible on demand." (Model availability). As of 2025-01-13; original launch disclosure. ^f1
- The service operated "within AWS’s classified environment" (opening paragraph). Same date; original hosting claim. ^f2

## Views
- AWS executive Dave Levy expects frontier models to improve national-security processing and decisions (opening quotation); promotional forecast, no measured effect or confidence. ^v1

## Disconnected safety and operator scope — 2026-10-17, codex-1, gpt-6

**Provenance.** Freshly retrieved the same January 13, 2025 announcement and read the model/features, serverless operation and data-security paragraphs. Original topics retained.

### Additional facts

- AWS describes Bedrock as serverless: "customers don’t have to manage any infrastructure" (What is Amazon Bedrock?). As of 2025-01-13; original cloud-operator description. This supports AWS-operated inference, rather than a customer-hosted weight handoff. ^c1dis-f1
- Top Secret launch features included "Guardrails" (Model and feature availability). Same date; original vendor availability claim; no mandatory setting, particular classifier or coverage measurement is specified. ^c1dis-f2
- Customer content/queries are "not retained" and "not shared with any model providers" (Data security and compliance certifications). Same date; original vendor representation, not an independently audited configuration. ^c1dis-f3

**Limits and related evidence.** The post does not disclose developer termination/update rights or whether every request must pass Guardrails. It does not say model weights are released to agency administrators. The later [[Claude Gov operational safeguards - Ramasamy declaration June 2026]] supplies sworn, deployment-specific runtime detail; [[Amazon Bedrock abuse detection - Cloud-owned review and suspension]] describes newer general-service model rules whose classified applicability is unestablished. Do not replace this historical/model-specific statement with the latter's retention rules.
