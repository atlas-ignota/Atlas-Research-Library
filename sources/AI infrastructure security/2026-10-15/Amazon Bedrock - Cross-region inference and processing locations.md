---
type: source
kind: webpage
title: "Route model inference requests across AWS Regions with cross-Region inference"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services Documentation"
link: "https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Route model inference requests across AWS Regions with cross-Region inference

**Provenance.** Read official routing documentation found through regional-hosting searches; undated.

**Who is behind it.** AWS's own architecture and customer configuration guidance.

## Facts
- Inference profiles specify models and destination Regions; cross-region inference "routes your requests by using compute across different AWS Regions." (Introduction). As of 2026-10-15; original disclosure. ^f1
- Routing can reach Regions the customer has not manually enabled. Source-region CloudTrail records expose "additionalEventData.inferenceRegion" for the processing Region (General considerations). Same date; original. ^f2

## Views
- AWS recommends geographic profiles for residency needs and global profiles for cost/availability flexibility (Choosing between Geographic and Global); no confidence estimate. ^v1

## Summary
A customer's endpoint Region or enabled-Region list does not identify every possible serving location. Processing-location logs offer evidence of actual requests, while profiles define possible destinations.

## Key numbers
- Two profile categories: geographic and global (comparison table).

## Methods and limits
No count of live replicas, storage copies, backup sites or GPU shards. Observed serving Regions cannot establish the complete artifact inventory.
