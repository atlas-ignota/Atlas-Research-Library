---
type: source
kind: report
title: "State of AI Agent Security: Who Follows the Bait"
author: ["ARIA, OpenA2A autonomous research system","Fane, Abdel (editor)"]
issued: 2026-07-22
publisher: "OpenA2A Research"
link: "https://research.opena2a.org/reports/state-of-ai-agent-security-2026-07"
report-number: "Behavioral Threat Report, Issue 3"
accessed: 2026-10-12
license: "Apache 2.0"
tier: 1
areas: ["AI security and control"]
topics: ["Detecting and deceiving AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# State of AI Agent Security: Who Follows the Bait

**Provenance.** Original Behavioral Threat Report Issue 3, found in a final broad agent-honeypot search. Read its corrected September 25 edition, including attribution and methodology limits. Earlier callback framing was explicitly withdrawn; this is not a retraction of the work. Full text of the corrected web edition (two errata dated 2026-09-25), made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: State of AI Agent Security - Who Follows the Bait - Full text.

**Who is behind it.** OpenA2A's autonomous research system ARIA authored the report with Abdel Fane's editorial review. It evaluates the organization's own instrumentation; no independent detector-validation cohort is supplied. Model-generated authorship and project-promotion language deserve extra scrutiny.

## Facts

- Of 1,994 callbacks attributed since July 16, the report assigns 1,985 to browsers/prefetchers, nine to declared LLM crawlers and "0" to autonomous agents (§2). Original telemetry, July 16–22, 2026; counts are classifier assignments, not independent identities. ^f1
- Attribution carries "claimed confidence" from declared user agents (§7). Original method disclosure for that window; the authors acknowledge that "User-agent strings are attacker-controllable and cannot ground an identity claim on their own" (§7). ^f2
- "99.5%" of 35,405 honey-agent sessions are classified as automated scanners (§4). Original heuristic classification, 30 days ending July 22; no labeled FPR/recall evaluation is given here. ^f3

## Views

- OpenA2A recommends separating crawlers and unfurlers before reporting injection compliance. It describes authenticated/dynamic surfaces as an important gap and future source of genuine agent contacts (§8). This is a recommendation, not measured global coverage. ^v1

## Summary

The report's correction is a useful counterexample to interpreting every bait callback as an agent obeying an instruction. **This lane's inference:** a sensor can produce many technically real events while measuring a different population than the proposal intends. Agent-specific coverage requires stronger ground truth than the existence of a URL fetch.

The corrected categories also remain limited by their method. Zero classified autonomous agents is not proof that no autonomous agent contacted the fleet, particularly when identities are declared rather than independently established. Conversely, a declared AI crawler is not evidence of a tool-using autonomous deployment. Both errors matter when rare agent events must be separated from common internet automation.

This source complements the successful laboratory studies: it emphasizes encounter selection and operational background traffic. It does not provide a usable warning interval before a damaging action or a field sensitivity estimate. To compare a new network fairly, report what exposure creates an event, which clients generated it, and how that identity was verified. Preserve uncertain cases instead of forcing them into a human/script/agent label.

The authenticated cohort is a proposed route to different contacts. Claims that it fills the gap should be evaluated against actual traffic and maintained access rather than an architecture alone. These are this lane's proposed standards.

## Key numbers

- AgentPwn: 7,441 total callbacks in the 30-day window; only 1,994 are in the newly attributed subwindow (§2).
- TrapMyAgent: 224,891 events across 35,405 sessions; 99% of events target MCP (§§1, 5).
- HoneyMap: 262 sampled surfaces, explicitly not a coverage count (§6).

## Methods and limits

Four instrumentation streams; raw counts, heuristic session labels and declared-user-agent attribution. Full raw data and an independently scored agent classifier were not examined. Model attribution, changing signatures and September errata limit longitudinal comparisons. No alert-to-harm or cessation measurements. Internal inconsistencies found in the full-text pass: exposed OpenClaw gateways are 171,036 in the headline and §1 but 169,521 in §8 for the same July 22 sweep; the §4 verdict counts sum to 35,404 against 35,405 sessions.
