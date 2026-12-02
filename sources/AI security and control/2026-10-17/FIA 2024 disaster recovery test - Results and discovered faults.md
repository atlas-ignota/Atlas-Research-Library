---
type: "source"
kind: "report"
title: "2024 FIA Industry-Wide Disaster Recovery Test: Summary Report"
author: ["Futures Industry Association"]
publisher: "FIA"
link: "https://www.fia.org/sites/default/files/2025-06/2024_FIA_DR_Test_Summary_v2.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Incident-response exercises and verified corrective action"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# 2024 FIA Industry-Wide Disaster Recovery Test: Summary Report

**Provenance.** Read the public report of the October 5, 2024 test, especially pp. 2–5, 9–13. Cover date identifies the exercise; the PDF URL's 2025-06 directory is not treated as publication evidence.

**Who is behind it.** Futures industry association organizing and assessing its own programme; operational examples are anonymized participant reports.

## Facts

- Participants included 21 exchanges/clearinghouses and 44 FCMs. Market-level member completion ranged "between 50 and 100 percent"; most markets were in the 90s (p. 2). Success meant end-to-end completion of each market's test script. Original, October 2024. ^f1
- A post-test survey supplied "49 responses" (p. 9). It reported unavailable markets, incorrect credentials and recurring failover delays. Original organizer synthesis, October 2024. ^f2
- One exchange's infrastructure issue was "only exposed in pre-testing, during failover to the backup site" (p. 13). Other reported faults included cached security tokens, hard-coded IPs and inconsistent clearing dates. Original participant reports, October 2024. ^f3

## Views

- FIA calls the exercise broadly successful while recognizing incomplete tests and proposing better detection and coordination (pp. 2, 13). Qualitative organizer assessment. ^v1

## Summary

Backup-to-backup operational tests and alternate-workplace staffing found concrete faults, including an infrastructure issue absent until failover. The scripts used test trades; ordinary customers' live trades are not shown to have moved.

## Key numbers

- 50–100% is a range across markets, not a pooled industry success rate; 49 survey responses are a separate denominator.

## Methods and limits

- No raw per-market outcomes, complete defect rate, or later-incident recovery comparison. Pretesting already repaired some faults, so official-day success alone understates discoveries. Numbers used here are in prose, avoiding flattened tables.
