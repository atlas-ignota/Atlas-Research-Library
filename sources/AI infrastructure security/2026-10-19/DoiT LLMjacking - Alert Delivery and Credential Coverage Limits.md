---
type: "source"
kind: "post"
title: "LLMjacking: When Attackers Run LLMs on Your AWS Bill"
author: ["Kang, Richard"]
issued: "2026-10-16"
publisher: "DoiT / Cloud Intelligence"
link: "https://www.doit.com/blog/llmjacking-when-attackers-run-claude-on-your-aws-bill"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# LLMjacking: When Attackers Run LLMs on Your AWS Bill

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/DoiT LLMjacking - Alert Delivery and Credential Coverage Limits.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Original DoiT blog HTML.

**Who is behind it.** Kang identifies himself as DoiT APJ Field Engineer Lead, Singapore. Article sells DoiT Cloud Intelligence alongside support observations. Data statement says figures cover DoiT-handled cases June-October 2026, anonymized and amounts case-reported.

## Facts

- Only two supported incidents were initially caught by customer monitoring or a DoiT alert; total incident denominator is not stated. Exact excerpt: "Only two of the incidents were first caught" (What we've seen in 2026). As of June-October 2026 support cases. Original anonymized DoiT support-team account. ^f1
- Multiple anomalies were detected without a recipient and consequently no one heard about them. Exact excerpt: "No notification target was set." (Part 2, 3. Anomaly detection, with the right knobs turned). As of June-October 2026 support cases. Original anonymized DoiT support-team account. ^f2
- A later abuse wave arrived six days into an open incident through a key not rotated. Exact excerpt: "six days into an open incident" (If it happens anyway, Hunt for persistence). As of June-October 2026 support cases. Original support account, case details unavailable. ^f3

## Views

- Richard Kang recommends connecting anomaly alerts to recipients and investigating surviving credentials after an incident. These are practitioner recommendations from DoiT’s support cases, not measured prevention guarantees. ^v1

## Summary

DoiT describes anonymized cloud-billing abuse cases handled by its support organization during June–October 2026. The sampled claims expose two distinct failure points: detection without notification delivery, and renewed abuse through credentials left active after initial response. The article reports that only two cases were first caught by customer monitoring or a DoiT alert, but does not state the complete incident denominator. It therefore cannot support a detection rate. Its observations are useful leads for studying the gap between an alert, an authorized response and effective cessation of abuse. They remain case-reported vendor evidence: underlying tickets, billing histories and credential inventories were not inspected. The article also markets DoiT products, and its recommended settings and service claims were not tested. No independent evidence establishes the general prevalence of the reported failures or the effectiveness of the proposed controls.

## Methods and limits

Read byline/data disclosure, incident summary, relevant monitoring and persistence sections. Operational configurations, images and external incident originals not tested.

## Source and versions

- https://www.doit.com/blog/llmjacking-when-attackers-run-claude-on-your-aws-bill
