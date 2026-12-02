---
type: source
kind: webpage
title: "Gemini Enterprise Agent Platform partner models for MaaS"
author: ["Google Cloud"]
issued: 2026-10-15
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/use-partner-models"
accessed: 2026-10-15
license: "Creative Commons Attribution 4.0; code samples Apache 2.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Gemini Enterprise Agent Platform partner models for MaaS

**Provenance.** Read the substantive official article, especially managed serving, endpoint scope and regulatory compliance. A former Vertex AI URL redirects to this renamed platform. The date is the displayed last-update date.

**Who is behind it.** Google Cloud describes its own managed product, with commercial incentives; this is no independent audit of weight custody.

## Facts
- Partner models including Claude are "offered as a managed API" and are serverless (Introduction). As of 2026-10-15; original service disclosure. ^f1
- "For regional endpoints, requests are served from your specified region." Global endpoints can serve from any model-supported Region; multi-region endpoints constrain processing to a broader geography (Regional, global, and multi-region endpoints). Same date; original. ^f2
- "the regionalization of data processing may vary" despite commitments about customer data at rest (Partner model regulatory compliance). Same date; original. ^f3

## Views
- Google presents global endpoints as improving availability and reducing errors; recommends regional endpoints when residency or model availability requires them (endpoint section). No quantitative confidence supplied. ^v1

## Summary
Claude's partner service is a managed API with several geographic scopes. Endpoint selection, stored customer data and model processing have distinct location semantics. A resource or endpoint is therefore insufficient evidence of where every artifact resides. [[Google FedRAMP implementation guide - Model hosting scope]] separately identifies Anthropic models as Google-managed.

## Key numbers
- Three endpoint scopes: regional, global, multi-region (f2); none counts replicas.

## Methods and limits
Official documentation only. No complete weight-copy count, storage/DR topology, plaintext-access roster or per-model replica census is published here. Current branding and model lists can change.
