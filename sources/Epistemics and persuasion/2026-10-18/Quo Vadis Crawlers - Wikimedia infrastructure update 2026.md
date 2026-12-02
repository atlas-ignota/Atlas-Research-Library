---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "Quo Vadis, Crawlers? Progress and what's next on safeguarding our infrastructure"
author: ["Mueller, Birgit","Danis, Chris","Lavagetto, Giuseppe"]
issued: "2026-03-26"
publisher: "Diff / Wikimedia Foundation"
link: "https://diff.wikimedia.org/2026/03/26/quo-vadis-crawlers-progress-and-whats-next-on-safeguarding-our-infrastructure/"
license: "CC BY-SA 4.0"
tier: 1
bib: "page"
---

# Quo Vadis, Crawlers? Progress and what's next on safeguarding our infrastructure

**Provenance.** Original operator follow-up read in full through fetch-source, including its April 15, 2026 correction. Found from the 2025 crawler post.

**Who is behind it.** The same Foundation engineering authors report their organization's mitigation program. Direct operational knowledge; incentives favor demonstrating progress and redirecting large commercial users to supported services.

## Facts

- The corrected account says it is blocking or throttling "about 30%" of all automated requests, referring to crawlers that violate policies (Prioritizing access). As of the April 15, 2026 update; original operator estimate, not 30% of human pageviews. ^f1
- The correction changes "from 25 to 30%" to include blocked media requests during the same period (Editors note, April 15). Original revision record. Cite the corrected figure and preserve the change of scope. ^f2
- The chart caption describes blocked/throttled requests as "about 1.5 billion daily", while warning that its 4xx series includes other unfulfilled requests (Legend). As of March-April 2026; original operator report. All 4xx responses are not abuse or blocked requests. ^f3

## Views

- The authors favor sustainable reuse through identification, rate limits, APIs and Wikimedia Enterprise. They identify residential proxies, browser impersonation and evasion as reasons legitimate humans and automated traffic are harder to distinguish. This is their operational assessment, not independent measurement of each crawler business. ^v1

## Summary

This follow-up documents implementation after the 2025 warning: revised robot policy, improved bot defenses, API governance work and global API rate limits. Its central measure is the proportion of automated requests blocked or throttled, rather than a change in readership or total scraping demand.

The edited article is especially useful for attribution discipline. The originally reported 25% became 30% when blocked media requests were included. That is a revised reporting scope, not necessarily an increase in blocking during an intervening period. Likewise the plotted 4xx responses include missing pages and other unsuccessful requests, so the complete curve cannot be labeled malicious traffic.

The authors frame legitimate bots and human contributors as priorities, rather than equating all automated use with abuse. They describe higher limits for well-identified tools and preferred access through APIs. Their planned Attribution API and media resilience work are prospective; the post supplies no controlled evaluation of whether the mitigations restore human reading, editor participation or financial sustainability.

## Key numbers

Corrected 30% blocked/throttled automated requests, previously 25%; approximately 1.5 billion blocked/throttled requests daily, within a broader 4xx series (f1-f3).

## Methods and limits

Operational self-report with a transparent correction. The denominator, response-code categories and policy-compliance classification differ from pageview measures in the October 2025 reader post.
