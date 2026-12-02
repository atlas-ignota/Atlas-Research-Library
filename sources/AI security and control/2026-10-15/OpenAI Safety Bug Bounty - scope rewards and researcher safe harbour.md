---
type: "source"
kind: "webpage"
title: "Safety Bug Bounty — OpenAI programme brief"
author: ["OpenAI"]
issued: "2026-08-07"
publisher: "OpenAI / Bugcrowd"
link: "https://bugcrowd.com/engagements/openai-safety"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Adoption of outside AI-security controls"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Safety Bug Bounty — OpenAI programme brief

**Provenance.** Official programme brief, August 7 revision, and public statistics fetched October 15 through the app's public JSON endpoints. Read alongside OpenAI's [March 25, 2026 public launch](https://openai.com/index/safety-bug-bounty/). Platform startsAt is July 29, 2025; that backend date is not the public-launch date.

**Who is behind it.** Developer-operated scope and award decisions with Bugcrowd administration; no independent outcomes audit.

## Facts
- The public dashboard returns 11 rewarded findings and a $1,850 average: "rewardedVulnerabilities":11; "averagePayout":"$1,850" (/statistics). The shared UI marks average payouts as "last 3 months". As of October 15, 2026; original platform record, not a bio-bounty payout total. ^f1
- The current standard bands are $250–$500 P4, $750–$1,500 P3, $2,500–$3,500 P2 and $5,500–$7,500 P1 (scope.rewardRangeData: "max":7500). Same as-of; offered schedule, with final amounts discretionary. ^f2
- The programme requires a reproducible active-product flaw, material harm, and actionable remediation. It covers harmful agent actions, connector/MCP misuse, sensitive-data exfiltration, proprietary reasoning disclosure and qualifying platform abuse; "Content Issues" remain out of scope (Program Rules; scope). Same as-of; original eligibility terms. ^f3
- OpenAI declares compliant "safety and security research" CFAA-authorized, waives conflicting terms for that research and promises no suits including its DMCA claims. It disclaims third-party authorization/indemnity (Safe Harbor). Same as-of; original contractual promise. Bugcrowd marks this programme full safe harbour, unlike its security programme's partial label. ^f4
- Tests must use researcher-controlled victim accounts; injection text must not be placed on public surfaces discoverable by real users or their agents (Program Rules: "test accounts owned by the researcher"). Same as-of; original noninterference requirements. ^f5

## Views
- OpenAI's launch says the programme fills material safety/abuse gaps outside conventional security vulnerabilities, while excluding general content-policy bypasses without demonstrated harm (Program overview). No effect estimate. ^v1

## Summary
The public safety route recognizes agent misuse that may not cross a conventional software security boundary. Its live brief explicitly lists Codex, browser agents and connectors. Eleven rewarded reports show uptake, but no public breakdown ties them to harm classes or particular fixes. The March launch post's third-party-injection criterion specifies at least 50% reproducibility; the live brief instead describes consistent reproducibility and possible high-impact probabilistic exceptions. Preserve these editions rather than treating either as timeless. Bio jailbreaking remains a separately selected, NDA-covered programme.

## Key numbers
- 11 rewards, $1,850 last-three-month average (statistics/UI; f1).
- Ordinary rewards $250–$7,500 (scope; f2).
- 50% injection reproducibility in March launch post (Agentic Risks); current brief uses a qualitative standard.

## Methods and limits
Public brief and telemetry only. No report-level case descriptions, payout sum, fix verification or NDA terms were exposed. The platform's full/partial labels do not determine protection against prosecutors or other parties.
