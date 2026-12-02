---
type: source
kind: report
title: "Adversarial Misuse of Generative AI"
author: ["Google Threat Intelligence Group"]
issued: 2025-01-29
publisher: "Google Cloud Blog"
link: "https://cloud.google.com/blog/topics/threat-intelligence/adversarial-misuse-generative-ai"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI-assisted cyber misuse incidents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Adversarial Misuse of Generative AI

**Provenance.** First GTIG series report, read in the original fetched article, including its executive-summary method and enforcement discussion. Article states the downloadable report is included in full. Full text: Adversarial Misuse of Generative AI (Google January 2025) - Full text.

**Who is behind it.** Google Threat Intelligence Group reports on Google's own platforms, combining threat tracking, private provider data and Mandiant incident-response expertise. It has strong visibility into known actors and a commercial interest in demonstrating useful security products and effective enforcement. No independent audit of its detection or shutdown claims is supplied.

## Facts

- The method correlates known actor/infrastructure signals with “activity on our platforms” (Executive Summary), then uses “analyst review and LLM-assisted analysis” of prompts. As of January 2025; original provider method. This is intelligence-led correlation, not a disclosed first classifier alert or partner tip for each case. ^f1
- Observed APT use spans “more than 20 countries” (Key Findings). As of January 2025; original usage sample, not countries with banned accounts or20 customer suspensions. ^f2
- DRAGONBRIDGE synthetic-presenter YouTube channels were terminated “immediately upon discovery” (IO section). As of January 2025; original channel-enforcement claim, not measured Gemini-account detection-to-ban latency. ^f3

## Views

- GTIG sees productivity improvements rather than novel offensive capabilities in these observed uses and proposes cross-ecosystem information-sharing. These are provider assessments of a selected observed population, without an experimental capability or enforcement counterfactual. ^v1

## Summary

The report examines government-backed APT and influence actors' use of the Gemini web application. Its strongest contribution to an enforcement series is the explicit investigative method: established knowledge of hostile actors gives Google signals to correlate with platform use, and analysts use language models to interpret prompt histories. This differs from discovering unknown misuse from content classifiers alone.

Country and group counts characterize the activity observed, not how many customer accounts were removed. Examples include research, scripting, phishing-content preparation and influence production. References to other LLMs and possible avoidance of Western monitoring do not establish a switch after a specific Google ban. YouTube removals illustrate an adjacent distribution intervention with a different service boundary.

## Key numbers

- More than20 countries describes observed APT groups (f2), with no published Gemini suspension total.

## Methods and limits

Known-actor correlation, analyst review and LLM-assisted analysis. No explicit overall observation-window endpoints, account-first-use/detection/ban dates, exact banned-account counts, false-positive rate, detection denominator or tracked account replacement after suspension. The channel-removal phrase cannot supply missing model-access clocks.

## 2026-10-19 — codex-2 — gpt-6 (Codex): DRAGONBRIDGE reach

**Provenance.** Re-read the original article's PRC-Linked Information Operations Actors section for the Epistemics and persuasion question. Existing topics retained.

### Facts

- DRAGONBRIDGE accounted for "approximately three quarters of this activity" in the paragraph on PRC-linked IO actors' Gemini use (PRC-Linked Information Operations Actors). Original provider usage observation reported January 29, 2025; this denominator is observed PRC-linked IO model use, not campaign output, views or the share of authentic audiences reached. ^c2reach-f1

### Views

- Google states that AI-generated video continued through 2024 but "has not resulted in significantly higher engagement from real viewers" (same section). Provider assessment, no disclosed controlled AI/no-AI reach test. It repeats its June 2024 distribution finding rather than supplying a new exact audience total. No numerical Breakout Scale rating or measured belief/vote effect is given. ^c2reach-v1

