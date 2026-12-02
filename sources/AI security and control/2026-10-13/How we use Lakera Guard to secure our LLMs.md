---
type: source
kind: post
title: "How we use Lakera Guard to secure our LLMs"
author: ["McMillin, Brooks","Wood, Adrian","Breitenbach, Mark","Damani, Aditya"]
issued: 2024-09-18
publisher: "Dropbox.Tech"
link: "https://dropbox.tech/security/how-we-use-lakera-guard-to-secure-our-llms"
accessed: 2026-10-13
tier: 1
areas: ["AI security and control"]
topics: ["Adoption of outside AI-security controls"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How we use Lakera Guard to secure our LLMs

**Provenance.** Complete adopter-authored engineering post read through the browser, found by searching for named Lakera customers. Full text wanted; this Codex lane cannot run network fetch-source.

**Who is behind it.** Dropbox engineers describe their own integration. Dropbox also invested in Lakera, giving this unusually specific customer account a commercial interest; it is not independent assurance.

## Facts

- Lakera's Docker container is operational: "we run as an internal service at Dropbox" (How we integrated Lakera Guard). As of 2024-09-18; original adopter account. One-product integration grew into an autoscaling service exposed through central ML libraries. ^f1
- Dropbox used externally built open-source Garak for customized vendor comparison: "an open-source LLM vulnerability scanner" (How we tested). As of publication; original account of adoption for evaluation, distinct from runtime enforcement. ^f2
- Joint work reportedly achieved a "7x improvement" in average latency for prompts longer than 8,000 characters (What we learned). As of publication; original customer measurement; absolute latency and comparison dataset are undisclosed. ^f3

## Views

- The authors identify mandatory in-house deployment, prompt privacy, long-context latency, confidence-score tuning and product-specific false positives as selection and rollout constraints (What we were looking for; What we learned). No quantified importance ranking. ^v1

## Summary

Dropbox selected Lakera for customer-facing LLM security after comparing commercial, open-source and internal options. Its teams required deployment within existing infrastructure, no retention or external transmission of prompt content, acceptable latency at long contexts and adjustable blocking thresholds. The procurement route was technical evaluation followed by integration and joint product engineering, with a subsequent investment in the supplier.

The integration began with one product calling Lakera's container. Dropbox then created an autoscaling internal service callable through its central machine-learning libraries. Prompt security chains query this service before model inference; output moderation chains screen responses. The model can be externally supplied or internally hosted. This is a documented operational adoption channel that concentrates integration work in a shared platform.

Security, product and machine-learning teams had to agree on acceptable performance and tune the product. Some false positives led back to input sanitization in the application. At publication, expansion to every LLM product was still planned. The post supplies neither a complete application inventory nor evidence of a completed company-wide rollout.

Its evaluation also compared incremental protection against each model's existing safeguards. The illustrative 90% versus 85% example explains that method; it is not a measured detection result.

## Key numbers

- More than 8,000 characters; reported 7x latency improvement (What we learned; ^f3). Characters are not tokens.
- One product at the start; company-wide expansion planned, with no completed adoption count (How we integrated; What we learned; ^f1).

## Methods and limits

Customized Garak attacks, model baselines, response timing, network-request and file-change checks. No released test corpus, absolute timings, operational incident series or independent efficacy audit; September 2024 is the evidence date, not verified October 2026 rollout status.
