---
type: source
kind: webpage
title: "Guardrails for OCI Generative AI"
author: ["Oracle"]
publisher: "Oracle"
link: "https://docs.oracle.com/en-us/iaas/Content/generative-ai/guardrails.htm"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Guardrails for OCI Generative AI

**Provenance.** Official OCI Generative AI documentation, guardrail defaults and dedicated endpoint sections read on 2026-10-19. No issue date shown.

**Who is behind it.** Vendor describing its own safety product. Benchmark praise elsewhere on the page is a vendor claim and was not independently evaluated.

## Facts

- The additional layer is optional: "By default, OCI Generative AI doesn’t apply this guardrail layer to the foundational models" (Using Guardrails in OCI Generative AI). As of 2026-10-19; original documented default. The sentence separately notes built-in model output filtering. ^f1
- Dedicated endpoints offer "Inform" and "Block" modes (Model Endpoints on Dedicated AI Clusters); the former reports findings and the latter rejects violations. Same date; original configuration distinction. ^f2

## Views

- Oracle recommends guardrails as configurable safety and compliance controls (opening), without promising identical performance across customer deployments. ^v1

## Summary

On-demand customers can call ApplyGuardrails. Customers can configure guards on supported chat and embedding endpoints on dedicated clusters in commercial regions. Optional endpoint integration can cover inputs and outputs; availability is distinct from mandatory screening.

## Key numbers

No provider enforcement counts.

## Methods and limits

Read text and mode descriptions; no deployed endpoint test. The document does not establish the default or support matrix for every imported model, nor any coverage of arbitrary OCI GPU VMs.
