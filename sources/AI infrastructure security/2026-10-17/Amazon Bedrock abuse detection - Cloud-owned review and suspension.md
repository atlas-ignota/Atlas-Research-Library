---
type: source
kind: webpage
title: "Amazon Bedrock abuse detection"
author: ["Amazon Web Services"]
publisher: "Amazon Bedrock User Guide"
link: "https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Amazon Bedrock abuse detection

**Provenance.** Read the entire substantive AWS guide: general automated detection, model-specific exceptions, CSAM and suspension. Found following current Bedrock safeguards links; this is a present general-service comparator to the January 2025 Top Secret launch.

**Who is behind it.** The cloud operator describes its own monitoring and policies. No independent audit or proof that these model-specific rules apply in classified partitions is supplied.

## Facts

- Some model-specific traffic is retained "for up to 30 days" (Model-specific abuse detection): classifier-flagged traffic for the listed proprietary OpenAI models, all traffic for Claude Fable 5/5.1. As read 2026-10-17; original vendor documentation. The named open OpenAI exceptions are excluded; this is not all Bedrock traffic. ^f1
- Retained content is handled by AWS and "not shared with third-party model providers" (same section). Same date; original vendor assertion. ^f2
- For Fable 5/5.1, classifier-flagged content may receive human review by AWS; eligible Enterprise Frontier Safeguards customers receive ZDR through December 31, 2026. Exact edition endpoint: "December 31, 2026". Same date; policy entitlement and future transition, not proof of deployment. ^f3
- AWS can request compliance information and "may suspend your access" for policy noncompliance or nonresponse (General information). Same date; operator-described enforcement, without stop-latency evidence. ^f4

## Views

- AWS presents automated detection and selective review as part of service abuse control. Its zero-operator-access claim is expressly subject to the page's model-specific and CSAM exceptions. No effectiveness confidence or external verification is offered. ^v1

## Summary

This guide demonstrates why developer visibility and hosted safeguards must be tracked separately. AWS says it can run automated detection, retain selected model inputs and outputs, review some classifier-flagged Claude traffic, request customer information, and suspend access while keeping retained content from the model developer.

Retention is model-specific. The page gives one rule for proprietary OpenAI models with named open-model exceptions, and another for Claude Fable 5 and 5.1. Enterprise Frontier Safeguards temporarily changes retention for eligible customers and describes planned customer-key/customer-bucket features. Plans should not be recorded as installed controls. CSAM detection is another distinct exception that can block requests and store/review flagged material.

The guide is not an amendment to the historical Top Secret announcement or proof of classified-region implementation. That announcement named Claude 3.5 Sonnet and said content was not retained or shared with providers. Differences in date, model and service partition prevent treating the newer general page as either a contradiction or evidence that the classified deployment now exports traffic. Actual classified rules remain missing.

## Key numbers

- Up to 30 days for the specified model traffic; EFS ZDR through 2026-12-31 (Model-specific abuse detection).
- No classifier accuracy, suspension latency or classified coverage figure.

## Methods and limits

Public AWS documentation, no actual contract/tenant inspection. See [[Amazon Bedrock in AWS Top Secret cloud - Claude 3.5 Sonnet]] and [[Anthropic on Bedrock Commercial Terms - Suspension delegation]].
