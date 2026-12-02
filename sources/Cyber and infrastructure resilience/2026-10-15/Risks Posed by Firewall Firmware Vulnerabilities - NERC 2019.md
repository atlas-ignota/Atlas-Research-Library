---
type: source
kind: report
title: "Risks Posed by Firewall Firmware Vulnerabilities"
author: ["North American Electric Reliability Corporation","WECC Event Analysis"]
issued: 2019-09-04
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/event-analysis/lessons-learned/20190901_risks_posed_by_firewall_firmware_vulnerabilities.pdf"
report-number: "Lesson Learned 20190901"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Risks Posed by Firewall Firmware Vulnerabilities

**Provenance.** Official four-page lesson, read completely after following FERC's 2020 inquiry. Publication date is printed on p.4, not inferred from the lesson number.

**Who is behind it.** NERC lesson sourced to WECC Event Analysis; anonymized entity/vendor account, with no independent raw logs. Guidance does not create new standards.

## Facts

- A common firewall vulnerability allowed unauthenticated reboots at a low-impact control center and multiple generation sites; outages occurred over a “10-hour time period”, each under five minutes (p.1). “no impact to generation” (p.1). Original incident account, published September 2019; not a measured blackout. ^f1
- A fix existed before the incident; rollout progressed from noncritical testing to an operating site overnight and then other common-hardware sites (pp.1–2). Redundant pairs “maintained communications during the reboots” (p.3). Original response/architecture observations. ^f2

## Views

- NERC recommends patch tracking, reduced internet exposure, segmentation, logs and redundant equipment, including beyond minimum low-impact obligations (pp.2–3). Single incident evidence; no national efficacy estimate. ^v1

## 2026-10-16 — codex-2 — gpt-6 (Codex)

**Provenance.** Re-read the complete official four-page PDF in this session; compared it with visually checked sPower FOIA reports. NERC itself anonymizes the company/vendor/date; linking to sPower is supported by the separate DOE/company documents, not this lesson alone.

### Facts
- NERC reports "These outages had no impact to generation" (p.1), although internet-facing firewall reboots interrupted communications for less than five minutes at a time over ten hours. Original WECC event account, published September 4, 2019. ^f-c2-20261016-1
- At sites with redundant pairs, "the secondary firewall maintained communications" while the primary rebooted (p.3). This is observed survival at those sites, not every site; it supports a redundancy mechanism without measuring national effectiveness. ^f-c2-20261016-2
- A firmware correction predated the event; formal vendor-update procedures were being developed but not yet practiced (p.2). Original response/process account; patch testing proceeded in a noncritical environment, one operating site, then remaining affected BES assets. ^f-c2-20261016-3

### Views
- NERC recommends minimized internet exposure, segmentation, patch review, log analysis and redundant equipment (pp.2–3). Single-event lessons; not a causal estimate of risk reduction or a new mandatory standard. ^v-c2-20261016-1

### Summary and limits
The lesson gives a direct technical explanation for correlated communications failure across low-impact sites using common firewall hardware. It also shows uneven consequences: sites with redundant firewall pairs retained communications, and generation was unaffected. This is therefore an operational visibility/communications case, not a demonstrated destructive or customer-load outage. The separate [[sPower March 2019 cyber event - OE-417 FOIA reports]] identifies the company and zero demand/customer loss. Its timestamps and the DOE email differ slightly from NERC's ten-hour sequence; preserve each original scope. No 500 MW exposed-capacity figure was verified in this original lesson or the released form. No new full-text transcription was made in this pass.

**Full-text handling, October 16 pass.** The complete public PDF was fetched/read; republication permission was not established for the analytic lesson. Full-text remains wanted pending a suitable basis.

