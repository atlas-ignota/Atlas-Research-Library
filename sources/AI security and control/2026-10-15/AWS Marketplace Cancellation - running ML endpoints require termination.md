---
type: "source"
kind: "webpage"
title: "Canceling product subscriptions"
author: ["Amazon Web Services"]
publisher: "AWS Marketplace Buyer Guide"
link: "https://docs.aws.amazon.com/marketplace/latest/buyerguide/cancel-subscription.html"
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

# Canceling product subscriptions

**Provenance.** Official buyer guide; read the machine-learning cancellation section on October 15, 2026.

**Who is behind it.** Marketplace operator's billing and resource-management guidance.

## Facts

- Buyers are instructed to terminate running ML training jobs, real-time endpoints and batch inference jobs before cancellation (“Canceling your machine learning subscription”). Quote: "Terminate any running real-time endpoints". As of access; original procedure. ^f1
- Cancellation prevents new algorithm/model launches, while "Otherwise, billing continues" if jobs/endpoints are not terminated (same section). Same as-of; original documented distinction. ^f2

## Views

AWS recommends terminating resources as part of cancellation; no safety-recall procedure is specified. ^v1

## Summary

Marketplace subscription state and execution-resource state are separate. Cancellation alone should not be treated as verified elimination of running inference.

## Key numbers

No recall-coverage, revocation-time or residual-endpoint count is provided.

## Methods and limits

Buyer cancellation guidance, not a seller takedown experiment or proof AWS lacks emergency powers. It establishes that the documented routine process includes separate resource termination.
