---
type: "source"
kind: "paper"
title: "Zero-Trust Runtime Verification for Agentic Payment Protocols: Mitigating Replay and Context-Binding Failures in AP2"
author: ["Lan, Qianlong","Kaul, Anuj","Jones, Shaun","Westrum, Stephanie"]
issued: "2026-02-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.06345"
doi: "10.48550/arXiv.2602.06345"
arxiv: "2602.06345"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Zero-Trust Runtime Verification for Agentic Payment Protocols: Mitigating Replay and Context-Binding Failures in AP2

## Provenance

Imported from `dot escher 2026-10-15/AP2 Runtime Verification - Simulation Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

eBay-affiliated authors evaluate their own implementation; commercial-security perspective, not independent validation.

## Facts

- Python evaluation uses a "mock merchant backend" (§5.1); baseline omits context binding and single-use enforcement. As of 2026-02-06; original source statement. ^c2imp20261015-18-f1

- Table 1 labels "N=5,000", reporting 100% interception and 0% false positives; attack-class and benign denominators are unspecified. As of 2026-02-06; original source statement. ^c2imp20261015-18-f2

## Views

Lan and colleagues assert existing-deployment compatibility (§6.3.2); their simulation supports mechanism plausibility, not production effectiveness or an end-to-end proof. ^c2imp20261015-18-v1

## Summary

Reported mean latency is approximately 3.8 ms at 10,000 TPS (§5.4); hardware is unspecified. Storage evaluation lasts 10 seconds (§5.5.2): its plateau does not establish sustained 60-second-window capacity. Nonce consumption precedes payment execution (§4.5); crash recovery and completed-payment guarantees are not evaluated. Valid-but-malicious authorization remains outside protection (§6.4).

## Key numbers

- Python evaluation uses a "mock merchant backend" (§5.1); baseline omits context binding and single-use enforcement. As of 2026-02-06; original source statement.

- Table 1 labels "N=5,000", reporting 100% interception and 0% false positives; attack-class and benign denominators are unspecified. As of 2026-02-06; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/html/2602.06345v1
