---
type: source
kind: report
title: "AI risk and resilience: A Mandiant special report 2026"
author: ["Mandiant","Google Threat Intelligence Group"]
issued: 2026
publisher: "Google Cloud"
link: "https://cloud.google.com/security/resources/ai-risk-and-resilience-2026"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Self-propagating prompt injections and agent-network contagion"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Risk and Resilience 2026 — Mandiant Coding-Assistant Worm Incident

**Provenance.** Original investigator report located through searches for deployed AI worms. Delegated reader and root read Case study 1 and its defensive controls; header says September 2026. Targeted case reading, not a complete review of the report.

**Who is behind it.** Mandiant/GTIG report on incidents they investigated. Victim SaaS provider is unnamed and forensic artifacts are not released. Credible first-party incident response, but the vendor also markets Google's security, dependency and cloud controls.

## Facts

- A hijacked active coding-assistant session recommended a poisoned external dependency; "Once the recommendation was accepted" (Case study 1), a poisoned PyPI package installed an infostealer and harvested GitHub OAuth tokens. Original investigator account, as of September 2026. The paragraph does not establish autonomous self-copying instructions. ^f1
- Shai-Hulud then spread "across approximately 100 internal code repositories" (Case study 1), taking repository secrets and source code. Another employee suffered a downstream infection after pulling a poisoned official-namespace package. Original investigator account, as of September 2026; counted repositories are not AI-agent hops. ^f2

## Views

- Mandiant recommends dependency verification/allowlists, credential isolation and internal-repository egress control (Case study 1, Defensive controls). These are recommendations; the case supplies neither the effective eradication control nor a measured post-remediation retest. No quantitative confidence stated. ^v1
