---
type: "source"
kind: "report"
title: "See What Happened: A Practitioner’s Playbook for Microsoft 365 Copilot and Azure AI Services"
author: ["Microsoft AeGIS Organization"]
publisher: "Microsoft"
link: "https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/security/See-What-Happened-AI-Investigation-Playbook.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["AI security incident response playbooks and coordination"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
issued: 2026
status: "unreviewed"
standing: "noncanonical"
---

# See What Happened: A Practitioner’s Playbook for Microsoft 365 Copilot and Azure AI Services

**Provenance.** Read V1.0 preface, telemetry prerequisites and investigation guidance; sampled analytic templates. Official launch June 9, 2026 linked below.

**Who is behind it.** Microsoft's AeGIS organization; vendor-specific operational guidance. Launch coauthor Phillip Misner is identified as Head of AI Incident Detection & Response.

## Facts

- The preface claims “operational experience running AI incident response at scale” (PDF p.2). Original experience assertion, June 2026; no case count supplied. ^f1
- “Audit logs do not store full prompt and response text.” (p.6). Original product-configuration limitation in this edition; content-level retrieval requires additional services. ^f2
- A jailbreak flag is a “detection signal, not a confirmed attack” (A3, p.11). Original interpretation guidance; false positives require context. ^f3

## Views

- Microsoft recommends enabling telemetry before investigations and correlating identity, resources, alerts and content evidence; thresholds require local tuning. ^v1

## Summary

The playbook provides Purview, Defender and Sentinel configuration, KQL investigation sequences, agent inventory and detection-rule templates. Its operational-experience claim is not accompanied by a case series or measured results. Licensing, preview features and changing schemas limit portability.

## Methods and limits

Prescriptive toolkit; no independent validation of current product behavior. Launch: https://www.microsoft.com/en-us/security/blog/2026/06/09/reconstructing-ai-activity-investigations/ .
