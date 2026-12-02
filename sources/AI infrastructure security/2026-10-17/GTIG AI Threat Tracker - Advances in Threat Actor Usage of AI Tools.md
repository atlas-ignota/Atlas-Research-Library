---
type: source
kind: report
title: "GTIG AI Threat Tracker: Advances in Threat Actor Usage of AI Tools"
author: ["Google Threat Intelligence Group"]
issued: 2025-11-05
publisher: "Google Cloud Blog"
link: "https://cloud.google.com/blog/topics/threat-intelligence/threat-actor-usage-of-ai-tools"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Provider misuse investigations and access enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GTIG AI Threat Tracker: Advances in Threat Actor Usage of AI Tools

**Provenance.** Original November GTIG update, fetched and read across its named actor and mitigation sections. Full text: GTIG AI Threat Tracker - Advances in Threat Actor Usage of AI Tools - Full text.

**Who is behind it.** Google Threat Intelligence Group reports on Google's own platforms, combining threat tracking, private provider data and Mandiant incident-response expertise. It has strong visibility into known actors and a commercial interest in demonstrating useful security products and effective enforcement. No independent audit of its detection or shutdown claims is supplied.

## Facts

- PROMPTFLUX was identified in early June 2025 and APT28's PROMPTSTEAL in June; APT41 Gemini use was observed throughout August 2025 (respective case sections). As of November 2025; original discovery/activity dates, not suspension dates or model-use start dates. Source wording: “In early June 2025” ^f1
- UNC1069's case states “We have disabled this account” (North Korea section). As of November 2025; original singular account-enforcement claim. Other cases refer to accounts/assets without exact totals. ^f2
- TEMP.Zagros disclosed a C2 domain and encryption key in debugging interactions; Google reports additional disruption following “operational security failures” (Iran section). As of November 2025; original provider account observations and claimed action, without a dated enforcement interval. ^f3
- PROMPTSTEAL used the Hugging Face/Qwen route (Russia section). As of November 2025; original malware analysis of another-model use, not evidence it moved there following a Google ban. Source wording: “queries an LLM (Qwen2.5-Coder-32B-Instruct)” ^f4

## Views

- GTIG argues models increasingly enter malware execution as well as preparation. Its mitigation discussion credits safety responses and subsequent classifier/model improvements, without establishing that a classifier originally discovered every named actor. ^v1

## Summary

This update includes a concrete singular-account termination for UNC1069 alongside broad asset-disabling claims for PROMPTFLUX, UNC4899, APT42 and other actors. It also describes a PRC-linked user reframing a request as a capture-the-flag exercise after an initial refusal, followed by Google disabling associated assets. Refusal and later customer enforcement are separate interventions.

The explicit June and August dates are valuable chronological anchors, but no corresponding exact ban date allows calculation of latency. Prompt leakage supplies operational intelligence, particularly for TEMP.Zagros. It may help a wider campaign disruption without demonstrating that all operator access or victim footholds ended.

## Key numbers

- One UNC1069 account explicitly disabled; aggregate suspended-account total absent (f2).
- Early June/June discovery and August activity anchors have no matching suspension endpoints (f1).

## Methods and limits

Provider prompt analysis and threat/malware tracking. Case-specific initiating leads are mostly not stated. No detection recall, false positives, ban-latency distribution, new-account recovery rate, or verified final operator cessation. Qwen use is not a measured migration outcome.
