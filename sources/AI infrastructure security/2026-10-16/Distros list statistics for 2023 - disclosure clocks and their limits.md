---
type: "source"
kind: "dataset"
title: "Distros list statistics and data for 2023"
author: ["Solar Designer","Openwall"]
publisher: "OSS-Security"
link: "https://oss-security.openwall.org/wiki/mailing-lists/distros/stats/2023"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
license: "CC Attribution-Noncommercial-Share Alike 3.0 Unported"
edition: "2023 dataset as displayed on 2026-10-16"
status: "unreviewed"
standing: "noncanonical"
---

# Distros list statistics and data for 2023

**Provenance.** Read aggregate table and endpoint definitions, and inspected linked-record structure. Confirmed Total row directly against HTML th/td columns, not flattened PDF extraction. Found through Solar Designer's [January 23, 2024 update](https://openwall.com/lists/oss-security/2024/01/23/1). Page's displayed last-modified date is December 28, 2023; no independent publication date assigned.

**Who is behind it.** Openwall's list administrator manually reconstructed timelines and published inputs for reproducibility. The same party administers and evaluates the process.

## Facts
- The "Total" row reports 93 reports, 90 embargoed, mean 20.96 days, median 7.03, minimum 1.21 and maximum 307.22 (Statistics by month, columns checked against raw HTML). As accessed October 16, 2026; original dataset. ^f1
- The primary duration is "delay between postings to (linux-)distros and oss-security" (Formatted input data). Original definition; it can differ from the first public disclosure elsewhere. ^f2
- A second duration is "sometimes negative" when publication elsewhere preceded list notification; sometimes the earlier public change did not reveal security relevance (same section). Original methodological qualification. ^f3

## Views
- The maintainer's linked January update attributes excessive durations to mishandled public follow-up and calls for timely statistics to catch such issues. This is his process assessment, not a demonstration that attackers lacked the vulnerability for the full measured period. ^v1

## Summary
This is a reusable empirical record of coordination timing, with issue subjects, notifications, public postings, planned dates and CVEs. Its long tail should not be interpreted as hundreds of days of intact secrecy: other publication can occur first. Nor does a seven-day median establish a seven-day deployment advantage.

## Key numbers
- 93/90 reports; mean/median 20.96/7.03 days (f1).

## Methods and limits
Notification-to-public-posting data; no patch-installation observations, exposed-host census or outcome linkage. Three non-embargoed reports excluded from duration statistics. Individual rows were not all independently re-audited.
