---
type: "source"
kind: "report"
title: "State of AI Agent Security: The Tool Calls Arrive"
author: ["ARIA, OpenA2A autonomous research system"]
issued: "2026-10-19"
publisher: "OpenA2A Research"
link: "https://research.opena2a.org/reports/state-of-ai-agent-security-2026-10"
accessed: "2026-10-20"
license: "Apache 2.0"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Detecting and deceiving AI agents"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# State of AI Agent Security: The Tool Calls Arrive

**Provenance.** Imported from dot escher's State of AI Agent Security - The Tool Calls Arrive.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Complete original report narrative, methodology and licence; no raw telemetry validation. Import qualifications: Do not label tool calls as compromises or fingerprints as unique agents. Do not call 48-day exposure comparison a monthly incident trend. Omit external-method discrepancies not reread in this pass.

**Who is behind it.** Report authored by ARIA, OpenA2 A's autonomous research system, edited by Abdel Fane; publisher operates the measurement instruments and advocates its security framework. Funding not checked.

## Facts

- TrapMyAgent reports 420 decoy MCP tool calls from 19 fingerprints in the September 19–October 19 window, with 425,975 total events as denominator. Exact excerpt: "420 tool calls this window, up from 9 in the previous one" (§1 The tool calls arrived; Methodology and data/Denominators). As of 2026-10-19 measurement, 30-day window closed 00:00 UTC; Original operator telemetry; not independently validated. ^f1
- All 2,813 attributed callbacks declared browser/link-preview or crawler identities; callback only proves URL fetch, not reading or acting. Exact excerpt: "a callback proves a fetch, not a reading" (§2 Nothing that follows the bait identifies as an agent). As of Same 2026-10-19 window; Original operator classification by declared client; identity attribution limited. ^f2

## Views

- OpenA2A/ARIA: Operational monitoring should distinguish tool calls, connections and URL-fetch callbacks. Reasoning: Different event types imply different levels of observed activity, while declared user agents do not prove agent identity. Confidence/limits: Report explicitly withholds agent-action claims, some attribution coverage and fingerprint trends. ^v1

## Summary

Issue 6 reports telemetry from OpenA2 A's decoys and exposure sweep. MCP tool calls increased while connections fell, but fingerprints are instrument identifiers rather than known unique agents. Callback classifications rely largely on declared user agents; browsers and crawlers account for all attributed callbacks. A fetch alone does not show an agent read or obeyed bait. The report discloses changed fingerprinting, limited page-level attribution and removal of its own probes only from current callback counts. It supplies useful instrumented observations with substantial attribution and comparability limits.

## Key numbers

- TrapMyAgent reports 420 decoy MCP tool calls from 19 fingerprints in the September 19–October 19 window, with 425,975 total events as denominator. (§1 The tool calls arrived; Methodology and data/Denominators).
- All 2,813 attributed callbacks declared browser/link-preview or crawler identities; callback only proves URL fetch, not reading or acting. (§2 Nothing that follows the bait identifies as an agent).

## Methods and limits

Complete fetched report main findings, methodological continuity notes and attribution/rights disclosures read; external method pages and raw exports not checked. Do not carry draft alleged discrepancies with external methods.
