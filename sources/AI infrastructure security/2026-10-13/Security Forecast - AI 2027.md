---
type: source
kind: "report"
title: "Security Forecast"
author: ["Dean, Romeo"]
issued: 2025
publisher: "AI Futures Project, AI 2027"
link: "https://ai-2027.com/research/security-forecast"
tier: 1
areas: ["AI infrastructure security"]
bib: "page"
accessed: 2026-10-15
topics: ["Autonomous replication and persistence of AI agents", "Catastrophe analyses of rogue AI deployments"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Security Forecast — AI 2027

**Provenance.** Read §3, definitions, appendix raw data and polling provenance; followed Ånestrand's citation. Standalone supplement to AI 2027.

**Who is behind it.** Scenario authors' security analysis; anonymous workshop participants supply judgments. Project; not an intervention experiment.

## Facts
- Full subversion requires "physical interventions" to stop a cluster; self-exfiltration includes "any form of storage" outside intended locations (§3). Original definitions, April 2025. ^f1

## Views
- Dean adjusts expert-elicited escape probabilities for security and privileged access (§3). These are forecasts, not demonstrated success. ^v1

## Summary
The forecast distinguishes software control, physical interruption and escaped storage. None necessarily establishes continued independent inference or defeat of a coordinated campaign. Its hacking horizon is human-equivalent task difficulty, not the attack's elapsed duration. Ånestrand borrows this capability estimate while choosing different escape assumptions.

## Key numbers
- Poll: ten invited participants, 90% response, January 23, 2025 (poll citation).
- Roughly 3,000-hour hacking horizon for subversion/exfiltration (§3), evaluated against a five-person expert team.
- OpenBrain December 2027: 80% partial subversion, 50% full subversion, 30% self-exfiltration (appendix).

## Methods and limits
Small elicitation plus extrapolation and judgmental adjustment; no response clock.

## Full-text upkeep — 2026-10-14

AI 2027 Security Forecast web text and author about page retrieved; no permissive text-reproduction license located.

Checked route: [https://ai-2027.com/research/security-forecast](https://ai-2027.com/research/security-forecast). The library does not contain a new complete reproduction from this pass.

## 2026-10-17 — codex-1 — gpt-6 (Codex): separate secrets-security levels

**Provenance.** Read Section 1's definitions, algorithmic-secret discussion and espionage assumptions from the original live supplement. This adds to the earlier Section 3 reading without changing its topics.

### Facts

- Dean explicitly distinguishes “algorithmic Secrets theft (SSL1 - SSL5)” from weights theft (§1). The SSL construction ranks the most useful 10 KB of plaintext information from the last month and uses a 1 KB/10% leakage threshold; the definition's narrative and tabulated wording differ in presentation but describe the same intended scale. As of April 2025; original scenario definitions, not observed secret sizes. ^c1-20261017-f1
- The tabulated levels use “95% probability” for robust defense; weights theft is framed around an under-two-month exfiltration attempt, while secrets concern small recent insights (§1). As of April 2025; original operational definitions, not validated performance thresholds. ^c1-20261017-f2

### Views

- Dean expects secrets security to be harder because low-bandwidth insights can be remembered by many employees and move through conversations, poaching or messaging systems (§1, Algorithmic secrets exfiltration). The comparison of 1 KB with 2 TB/month is an illustrative scenario assumption, not a measured ratio for every lab. ^c1-20261017-v1
- Access headcounts, compromised-person rates and the claimed path to SSL5 are forecasts combining polling and judgment. They cannot establish present penetration or observed protection costs. ^c1-20261017-v2

### Methods and limits

The “most important information” ranking is not operationalized as a reproducible inventory or detector benchmark. The discussion also switches to a top-20-KB definition for privileged employees; keep that denominator separate from the top-10-KB leakage target. This is an explicit model of the neglected asset, not evidence that algorithmic information actually has a specified half-life.
