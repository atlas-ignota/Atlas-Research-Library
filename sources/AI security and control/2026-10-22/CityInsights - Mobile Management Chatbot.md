---
type: source
kind: report
title: "CityInsights - Mobile Management Chatbot"
author: ["City Developments Limited", "Knovel Engineering"]
publisher: "AI Verify Foundation"
link: "https://go.gov.sg/sandbox-cdlxknovel"
accessed: 2026-10-22
tier: 2
areas: ["AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (imported escher dot)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-origin: "dot escher 2026-10-22/CityInsights - Mobile Management Chatbot.md"
---

# CityInsights - Mobile Management Chatbot

## Provenance

Imported Escher draft. Parallel reader read the eight-page original PDF and visually checked account/domain scope and rights; importer reviewed quoted passages. Copyright is 2026; a publication date was not established, so issued is omitted. No DOI/arXiv identifier found. PDF has no printed folios.

**Full-text restriction.** plain "All rights reserved" and no reuse licence; notice on PDF p. 8. No full text made.

## Who is behind it

CDL and commercial tester Knovel report their own deployment/testing; proprietary tooling and no independent replication.

## Facts

- Undated report, accessed 2026-10-22; original architecture: supervisor "role verification" precedes domain retrieval; tests cover seven accounts/four domains (PDF pp. 2, 5). ^f1
- Undated report, accessed 2026-10-22; original tester account: combined conversational context/indirect phrasing disclosed restricted data; regression testing reports "RBAC bypass closed" after remediation (PDF pp. 3, 8). ^f2
- Undated report, accessed 2026-10-22; original retest: "reasoning traces" were refused as out of scope after remediation, degrading explainability (PDF p. 8). ^f3

## Views

- Authors recommend permission-boundary and regression testing (PDF p. 8). ^v1

## Summary

The case connects authorization testing, targeted fixes and a new explainability regression. Reported closure is application-specific, with side effects requiring retest.

## Key numbers

- Seven accounts across four domains (PDF p. 5).

## Methods and limits

- No raw logs or failure denominator published. Prelaunch, preproduction and production descriptions coexist (PDF pp. 3, 6).
