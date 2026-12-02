---
archived: "https://web.archive.org/web/20251231164009id_/https://go.otorio.com/hubfs/Whitepapers%20and%20Reports/whitepaper%20-%20Industrial%20wireless%20IoT%20research.pdf"
type: source
kind: report
title: "Industrial Wireless IoT - The direct path to your Level 0"
author: ["OTORIO"]
issued: 2023
publisher: "OTORIO"
link: "https://go.otorio.com/hubfs/Whitepapers%20and%20Reports/whitepaper%20-%20Industrial%20wireless%20IoT%20research.pdf"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Industrial Wireless IoT - The direct path to your Level 0

**Provenance.** Original 2023 report found through industrial-cellular exposure searches. Read indexed PDF pp. 1–9; helper and PDF rendering both returned 403. The initial indexed-only table reading was provisional; the recovery addendum below records a later image check.

**Who is behind it.** OT-security vendor, working with researchers from FortiGuard Labs (identified in the recovered report’s closing remarks). Laboratory research and search-engine examples, with commercial incentives.

## Facts

- The p. 8 vendor/count rows read Sierra Wireless "96,715"; Teltonika "37,100"; InHand "13,990"; Moxa "1,782"; ETIC "1,538". Original Shodan-filter results; scan date unspecified within this 2023 report, not current counts, confirmed vulnerabilities or victims. The recovery addendum below verifies all five alignments. ^f1
- Filters use "Shodan" ACEmanager/Teltonika titles and InHand/Moxa/ETIC HTML signatures (p. 8). They identify exposed web services; precision, recall and deduplication are unreported. ^f2
- Report describes authenticated "CVE-2022-46649" as bypassing an earlier AirLink fix (p. 9), distinct from unauthenticated internet reachability. Original laboratory analysis; as of 2023. ^f3

## Views

- OTORIO treats wireless/cloud management as paths around conventional network segmentation (pp. 1, 6–7); no measured incident probability. ^v1

## Summary

Reports cellular, nearby-wireless and cloud-management attack surfaces. Its per-vendor exposure examples fill a coverage gap but cannot establish utility ownership or patch adoption.

## Key numbers

Five p. 8 vendor rows in f1, subsequently checked against the rendered page in the recovery addendum.

## Methods and limits

Exact scan timing is missing; rendered table validation was completed in the recovery addendum; no counts for Digi, Cradlepoint or Robustel.
