---
type: source
kind: article
title: "One line of malicious npm code led to massive Postmark email heist"
author: ["Lyons, Jessica"]
issued: 2025-09-29
publisher: "The Register"
link: "https://www.theregister.com/security/2025/09/29/fake-postmark-mcp-npm-package-stole-emails-with-one-liner/509095?td=keepreading"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["MCP tool-server security and registry trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# One line of malicious npm code led to massive Postmark email heist

**Provenance.** Read original reporting, including a post-publication Postmark response. Retained for the reporter's provider interview and explicit estimation assumptions, not as a substitute for artifact analysis.

**Who is behind it.** Technology journalist Jessica Lyons reports statements from Postmark and Koi. Koi's CTO Idan Dardikman provides impact estimates; the headline is stronger than the measured evidence.

## Facts

- Postmark told the reporter it knew of "only one Postmark customer that actually used the affected package" (opening account, updated after publication). Article published 2025-09-29; update date unstated, as read 2026-10-19. Direct interview reporting, not a census of all affected users. ^f1
- Koi says it was downloaded "about 1,500 times in a week" (opening account). Same date; repeats Koi's package-download figure, not malicious-version installs or confirmed victims. ^f2

## Views

- Dardikman assumes 20% of weekly downloads represent active use, estimates roughly 300 organizations and 10–50 emails per day each, then derives 3,000–15,000 emails daily. These are assumptions and extrapolation, not observed exfiltration counts (It's a warning shot section). ^v1

## Summary

Public distribution and malicious code are established by other sources. This report shows why frequently repeated harm totals need qualifications: npm downloads, actual use, affected customers and copied emails have different denominators. One known customer is a lower bound on provider awareness.

## Key numbers

- 1,500/week: Koi's downloads claim. One: Postmark customers known to the provider. Neither establishes total victims.

## Methods and limits

Original reporting plus repeated researcher claims. The original Koi post currently redirects, preventing direct rereading of its methodology in this run. No independent traffic or loss measurements.
