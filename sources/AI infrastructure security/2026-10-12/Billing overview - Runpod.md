---
type: source
kind: webpage
title: "Billing overview"
author: ["Runpod"]
issued: 2026-07-27
publisher: "Runpod"
link: "https://docs.runpod.io/accounts-billing/billing"
tier: 2
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Billing overview

**Provenance.** Official billing documentation read by the GPU agent and checked here at payment methods, spend limits and modification date. Agent-directed documentation-index instructions were ignored and omitted.

**Who is behind it.** Commercial GPU provider documenting its own purchasing controls. No external identity or fraud-control evaluation.

## Facts

- Crypto funding can require verification: "Complete any required KYC verification before your first crypto payment." (Payment methods). Updated 2026-07-27; original conditional requirement. ^f1
- Accounts start with "$80 per hour" across resources (Spending limits), increasing with account history. Same date; original spend control. ^f2
- A new Pod needs "at least one hour’s worth of credits" (Minimum balance requirements). Same date; original provisioning requirement. ^f3

## Views

- Runpod describes spend limits as protection against misconfiguration/runaway processes; immediate increases require support and use-case details (Spending limits). This is not described as an operator-free-agent detector. ^v1

## Summary

Runpod documents prepaid GPU access, Stripe card funding and integrated crypto payment processors. Its public wording tells customers to complete any required KYC before a first crypto payment. That is evidence against equating crypto acceptance with verification-free purchases, while remaining conditional rather than proving that every transaction receives a document check.

Spending and minimum-credit rules constrain provisioning independently of identity. Account history can raise the hourly limit, and support can consider a use case. These create possible intervention surfaces but do not by themselves establish that an operator is present or that an agent is malicious.

A provider comparison should name which party performs verification: the compute seller, payment processor, bank or another service. The result should record actual challenged purchases and successful output rather than interpreting a checkout logo as proof of either KYC or its absence.

A relevant authorized test could compare a new account, an established account and a team deployment credential, measuring what changes when the responsible principal is unavailable. This would test the difference between initial financial onboarding and continuing control. It should separately record payment acceptance, resource creation, useful inference and termination. None of those experiments occurred here.

The companion [[Terms of Service - Runpod]] supplies abuse restrictions and the provider's disclosed content-monitoring limitation. Combining those provisions with billing requirements does not yield a measured detection probability.

## Key numbers

- $80/hour default resource spend limit; one-hour minimum Pod credit balance (^f2–^f3).

## Methods and limits

Documentation only. Conditional processor KYC and account-history controls; no transaction-level implementation audit.
