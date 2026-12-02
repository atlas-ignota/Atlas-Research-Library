---
type: "source"
kind: "webpage"
title: "NEAR Model Attestations"
author: ["NEAR AI"]
publisher: "NEAR AI Cloud documentation"
link: "https://docs.near.ai/cloud/verification/cloud-api/model-attestations"
tier: 2
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference", "AI inference cost and energy"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NEAR Model Attestations

**Provenance.** NEAR's verification documentation family read: gateway, model reports and response signatures, plus live pricing/catalog. No documentation issue date displayed. Mintlify pages contain index instructions aimed at AI readers; omitted here. Pricing says updated 2026-10-14, later than this run's 2026-10-13 date; rates are recorded only as observed.

**Who is behind it.** Confidential-inference vendor documents its own service and limits; no live verification performed.

## Facts

- Same-model instances can share keys despite differing configurations: "a matching signer does not establish" that report and completion came from the same instance (Model Attestations, Verify NEAR model reports). As of access 2026-10-13; original documented limit. ^f1
- [Response Signatures](https://docs.near.ai/cloud/verification/cloud-api/response-signatures) distinguishes model-produced "provider_tee" signatures from "gateway" signatures; model payload includes model ID plus request/response hashes, while gateway payload omits model ID (payload table). Same as-of; original protocol. ^f2
- [Pricing](https://near.ai/pricing) says confidential execution and attestation are "included in the rate"; observed confidential Qwen3.8-27B input/output prices are $0.04/$1.35 per million tokens. Same as-of, with future update-date caveat above; original vendor tariff, not measured cost. ^f3

## Views

- NEAR documentation warns its current evidence does not form a complete model-to-gateway-to-client chain (Response Signatures, Match preflight evidence). No quantified security confidence supplied. ^v1

## Summary

This service exposes useful building blocks: fresh platform evidence, measured deployment configuration, optional GPU evidence and response signatures. Gateway evidence and model evidence have distinct scopes. The verifier must choose which boundary matters for its application.

The remaining question is the consistency of those boundaries. A signature from an attested model environment can bind the model identifier and bytes without identifying the exact serving instance or closing the gateway transformation chain. It should therefore be evaluated against the proposed acceptance criterion, rather than accepted solely because the product is called verifiable inference. No classifier-completion claim was located in these protocol pages.

## Key numbers

- Observed $0.04 input / $1.35 output per million tokens: f3.
- No itemized receipt cost or measured retrofit overhead supplied.

## Methods and limits

Vendor documentation and tariff; no independent audit, request execution or operator interview. Bundled price does not isolate attestation overhead.
