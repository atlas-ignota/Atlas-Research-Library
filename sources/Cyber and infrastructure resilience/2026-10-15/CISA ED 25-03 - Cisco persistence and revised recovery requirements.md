---
type: source
kind: report
title: "ED 25-03: Identify and Mitigate Potential Compromise of Cisco Devices"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2025-09-25
publisher: "CISA"
link: "https://www.cisa.gov/news-events/directives/ed-25-03-identify-and-mitigate-potential-compromise-cisco-devices"
report-number: "Emergency Directive 25-03; V1 updated 2026-04-23"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Federal cyber directives and verified remediation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ED 25-03: Identify and Mitigate Potential Compromise of Cisco Devices

**Provenance.** Official directive page, including original September 2025 text, November 12 implementation note and April 23, 2026 V1. Browser returned 403; prescribed fetch-source helper recovered the page. Main text read in full. CISA ED 25-03 - Cisco persistence and revised recovery requirements - Full text.

**Who is behind it.** CISA's mandatory direction to covered federal civilian agencies. A deadline and agency self-report are not independent evidence of completed eradication.

## Facts
- September 2025 guidance required compromised devices be disconnected, "but do not power off" (original Required Actions 2). As of September 25, 2025; original directive preserving forensic access. ^f1
- The order for end-of-support appliances with no detected compromise was "Permanently disconnect these devices" by September 30 (original Required Actions 3). As of September 2025; a retirement order with mission-critical exception, not observed replacements. ^f2
- CISA found agencies marking devices patched after installing "a version of the software that is still vulnerable" (November 12 implementation note). As of November 2025; original analysis of agency reports, without a public count. ^f3
- V1 states the original updates "does not necessarily remove an existing threat actor" (V1 Background). As of April 23, 2026; original CISA assessment explaining revised action. ^f4

## Views
- CISA directs renewed inventory and forensic submission; confirmed compromises require incident-response coordination. Devices without detected compromise must receive applicable fixes and physical power removal by April 30, 2026 (V1 Required Actions 3–4). These are official instructions, not measured successful recoveries. ^v1

## Summary
Initial response combined urgent diagnostics, patching, retirement of unsupported hardware and status reporting. November's version-selection errors and April's persistence discovery materially limit any inference that first-round patch compliance established trust.

V1's FIRESTARTER response concerns Firepower/Secure Firewall persistence, distinct from the original ASA bootloader/ROM modification. The page retains both editions; original and updated deadlines should not be conflated.

## Key numbers
- September 26, 2025 core-dump/patch deadline; September 30 retirement; October 2 inventory report.
- April 24, 2026 new forensic/patch deadline; April 30 physical reset; May 1 inventory report.
- Follow-on updates within 48 hours. These are required intervals, not empirical repair durations.

## Methods and limits
Normative directive and limited implementation observation. No public victim-by-victim clean-baseline test, completed replacement count, time distribution or cost. [Supplemental instructions](https://www.cisa.gov/news-events/directives/supplemental-direction-ed-25-03-core-dump-and-hunt-instructions), also read, require model-specific sequencing, preserving evidence first, and complete removal of redundant power for one minute when directed.

## 2026-10-15 — codex-1 — gpt-6 — cross-agency outcome-report trail

**Provenance.** Re-read the retained directive's CISA Actions and reporting sections while searching for aggregate compliance outcomes. Existing topics are preserved.

### Facts
- The original directive promised a status report by February 1, 2026, and V1 an updated report by August 1, 2026, identifying "cross-agency status and outstanding issues" (CISA Actions 4–5). As of V1, April 23, 2026; original reporting commitments to DHS, the National Cyber Director, OMB and the federal CISO, rather than public reports located by this run. ^f5

### Outcome limits
No public copy of those aggregate reports or quantitative deadline, disconnection, rebuild/replacement or verified-cleanliness totals was located in targeted CISA, GAO, OIG and congressional searches through October 15, 2026. This is a search result, not proof the reports were not delivered. The November inaccurate-patch reports and the one-agency FIRESTARTER persistence case establish failures of first-round remediation, without giving their prevalence. The January 8, 2026 ten-directive retirement list does not include ED 25-03. See [[CISA retirement of ten emergency directives - limits of closure evidence]].
