---
type: source
kind: post
title: "Leaky Vessels: Docker and runc container breakout vulnerabilities (January 2024)"
author: ["Smith, Jamie"]
issued: 2024-01-31
publisher: "Snyk Labs"
link: "https://labs.snyk.io/resources/leaky-vessels-docker-runc-container-breakout-vulnerabilities/"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Leaky Vessels: Docker and runc container breakout vulnerabilities (January 2024)

## Provenance

Finder’s original coordinated-disclosure account, read through both timeline tables and limits. Current page says last updated 28 September 2026; the historical chronology remains explicitly dated.

## Who is behind it

Rory McNamara and Snyk’s research team discovered the flaws; Jamie Smith’s Snyk article explains them and promotes Snyk detectors. Firsthand disclosure chronology; product-security marketing is also present.

## Facts

- Discovery and PoC validation began the week of 20 November 2023, with the first vendor report sent 11 December. Exact source text: "11-Dec-2023" (Anatomy of a disclosure). As of 2024-01-31; original source statement, not independently reproduced. ^f1

- The public runc 1.1.12 release and coordinated announcement occurred on 31 January 2024. Exact source text: "Runc released version 1.1.12" (Anatomy of a disclosure). As of 2024-01-31; original source statement, not independently reproduced. ^f2

- The package has four CVEs, but only 21626 is runc; 23651/23652/23653 are BuildKit issues. Exact source text: "four vulnerabilities" (About the vulnerabilities). As of 2024-01-31; original source statement, not independently reproduced. ^f3

- Patches were sent to the runc security list before public announcement, on 17 January. Exact source text: "including the patches & embargo date" (Anatomy of a disclosure). As of 2024-01-31; original source statement, not independently reproduced. ^f4

## Views

- Snyk recommends upgrading affected container engines and build tools and using contextual detection. No claim of measured detector recall or a confidence interval is provided. ^v1

## Summary

This source gives a report-to-public-fix chronology missing from advisory publication dates. Initial reporting on 11 December to the 31 January release spans 51 calendar days; the security list had patches two weeks before public release. Counting release-day disclosure as a zero-day fix interval would erase that work. The four-item Leaky Vessels label covers one runc flaw and three BuildKit flaws, with several attack variants inside the runc advisory. It is a coordinated research finding, not a record of four live intrusions. The detection tooling offered alongside disclosure does not show that an attempted escape was detected while occurring.

## Key numbers

51 calendar days initial report to public release (reader calculation); 14 days security-list patch distribution to release. Four named CVEs split 1 runc / 3 BuildKit (f1–f4).

## Methods and limits

No individual award or research labor cost; PoCs are reported, not independently run. No live attacker encounter or measured monitoring result. Vendor-specific rollout announcements do not establish all installations updated.
