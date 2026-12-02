---
type: source
kind: report
title: "Service Incident Report: November 18, 2025"
author: ["OpusFlow"]
issued: 2025-11-18
publisher: "OpusFlow"
link: "https://opusflow.io/wp-content/uploads/2025/11/Service-Incident-Report_-November-18-2025-EN-1.pdf"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Service Incident Report: November 18, 2025

**Provenance.** Four-page original customer PDF read through browser PDF extraction; fetch-source returned HTTP 403. English edition.

**Who is behind it.** OpusFlow describes its own software-platform recovery. No independent validation or customer-volume denominator; forward-looking reliability language is a commitment.

## Facts
- PDF/chart generation reached a "near 100% failure rate" (p. 2, Impact Analysis); some Belgian users also lost login access. As of 2025-11-18; original customer report. ^f1
- Generation services moved to a backup cluster with "direct traffic ingress" bypassing Cloudflare (p. 4, Resolution). As of 2025-11-18; original, not evidence of changing cloud vendors. ^f2
- Generation returned to 100% reported success after migration: "Service Restored." (p. 3, 15:41 entry). As of 2025-11-18; original reported recovery. ^f3

## Views
- OpusFlow proposes permanent alternate channels, automated checks and diverse login routes (p. 4); these were future work. ^v1

## Summary
The team restored generation through a separate ingress rather than waiting for upstream recovery. Belgian login depended on a different recovery path, so the generation migration alone did not establish all-function continuity.

## Key numbers
- CET: first errors 12:48; mitigation decision 15:15; migration 15:30–15:41 (pp. 1–3).
- Calculated first-error-to-generation-recovery interval: 173 minutes; execution interval 11 minutes.

## Methods and limits
Customer timeline, not independently measured. Its Cloudflare status milestones differ from Cloudflare's later postmortem; use its own functional endpoints rather than reconciling provider duration from this account.
