---
type: "source"
kind: "webpage"
title: "Model lifecycle"
author: ["Amazon Web Services"]
publisher: "Amazon Bedrock User Guide"
link: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Cloud cancellation and workload termination"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Model lifecycle

**Provenance.** Official AWS page for models launched September 7, 2026 onward; read in full. Earlier models are governed by a separate legacy page.

**Who is behind it.** Hosting provider's policy, not independent availability testing.

## Facts

- Most models have six-month legacy notice; some have 45 days. Bedrock dates can differ from developers' dates (“Model lifecycle”). Quote: "45 days". As of October 15, 2026; original policy. ^f1
- At EOL requests fail across AWS Regions, except a "private arrangement" for access. Migration "will not happen automatically" (“Legacy and end-of-life”). Same as-of; original policy. ^f2
- Existing customized deployments can continue in Legacy, and new custom on-demand deployments may be created; new fine-tuning and new provisioned-throughput endpoints are restricted (same section). Quote: "Create a new custom model deployment". Same as-of; original policy. ^f3

## Views

AWS urges migration before EOL, without measuring customer completion. ^v1

## Summary

Legacy is a restricted distribution stage, not revocation. EOL can enforce stopping, but private arrangements and customized deployments require explicit scope. The page separately ties GPT-6.1 Sol to OpenAI's safety/compliance exceptions.

## Key numbers

Six months or 45 days; existing access may lapse after 15 days' inactivity (policy).

## Methods and limits

Applies to the stated launch cohort; not an audit of imported weights or marketplace endpoints.
