---
type: "source"
kind: "report"
title: "Incidents/2026-05-13 wdqs"
author: ["Wikimedia Foundation"]
publisher: "Wikitech, Wikimedia Foundation"
link: "https://wikitech.wikimedia.org/w/index.php?title=Incidents/2026-05-13_wdqs&oldid=2414239"
report-number: "2026-05-13 wdqs"
edition: "Final revision 2414239, last edited 2026-05-15 11:08 UTC; first publication date not established."
accessed: "2026-10-20"
license: "Creative Commons Attribution-ShareAlike"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Incidents/2026-05-13 wdqs

**Provenance.** Imported from dot escher's Wikidata Query Service May 2026 Outage - Sampling Blind Spot and Recovery.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Pinned revision 2414239, final status, revision timestamp 2026-05-15 11:08, complete publication narrative and footer; no linked assets or private systems accessed. Import qualifications: Use kind report; incident-report is outside the supplied kind schema. May 15 is the pinned revision date, not established first publication. The title’s May 13 date differs from the May 7–11 incident window. Remove the malformed metadata fragment before genuine Summary text during conversion.

**Who is behind it.** Wikimedia responders publish a first-party service incident report; underlying logs, tickets and telemetry were not independently checked.

## Facts

- The operator reports stale data exceeding twenty hours on six nodes and about half of external endpoint requests timing out at peak. Exact excerpt: "We serve stale data for >20 hours from 6 nodes, and at peak 50% of WDQS external endpoint requests were timing out for users." (Summary, Impact). As of Incident 2026-05-07–2026-05-11; Original source report; not independently replicated. ^f1
- Initial rate limits used a one-in-128 sample of incoming Wikimedia web requests. Deeper WDQS logs later revealed a scraper absent from that sample; targeted limits restored timeout rates to baseline. Exact excerpt: "a 1-in-128 sample of all incoming web requests across Wikimedia projects" (Summary). As of 2026-05-08 limits; 2026-05-11 discovery; Original source report; not independently replicated. ^f2
- The dated timeline records outage end at 13:50 UTC on May 11. Exact excerpt: "2026-05-11 13:50 OUTAGE ENDS" (Timeline, dated list). As of 2026-05-11 13:50 UTC; Original source report; not independently replicated. ^f3
- The timeline separately records all consumers caught up at 15:30 UTC. Exact excerpt: "2026-05-11 15:30 post-outage cleanup finished. all consumers have caught up" (Timeline, dated list). As of 2026-05-11 15:30 UTC; Original source report; not independently replicated. ^f4
- At 16:40 UTC, responders lifted rate-limit rules that had inadvertently affected legitimate traffic. Exact excerpt: "2026-05-11 16:40 Ryan Kemper lifts rate limit rules that have accidentally impacted legitimate traffic." (Timeline, dated list). As of 2026-05-11 16:40 UTC; Original source report; not independently replicated. ^f5

## Views

- Wikimedia incident responders: Turnilo sampling alone is insufficient for deciding which actors need limits. Reasoning: Direct service logs exposed traffic missing from the aggregate sample; runbook and telemetry improvements were recorded. Confidence/limits: Operational lesson; no formal confidence stated. ^v1

## Summary

This final incident revision describes WDQS overload beginning May 7 and persisting through weekend mitigation attempts. Stale data and high timeout rates reflected both query overload and throttling of update consumers. Rate-limit decisions initially used sampled web traffic and missed a scraper found through direct service logs on May 11. Targeted limits returned timeouts to baseline. The timeline distinguishes outage end, consumers catching up and removal of rules harming legitimate requests. The report does not attribute the scraping to OpenAI. It supplies service-recovery evidence, rather than agent eradication or durable cessation.

## Key numbers

- Initial rate limits used a one-in-128 sample of incoming Wikimedia web requests. Deeper WDQS logs later revealed a scraper absent from that sample; targeted limits restored timeout rates to baseline. (Summary).
- The dated timeline records outage end at 13:50 UTC on May 11. (Timeline, dated list).
- The timeline separately records all consumers caught up at 15:30 UTC. (Timeline, dated list).
- At 16:40 UTC, responders lifted rate-limit rules that had inadvertently affected legitimate traffic. (Timeline, dated list).

## Methods and limits

Complete incident text, final status, dated timeline, conclusions and actionables read. No internal communications, linked tickets, runbooks, raw logs or current work completion independently checked.

## Other versions and related editions

- https://wikitech.wikimedia.org/wiki/Incidents/2026-05-13_wdqs
