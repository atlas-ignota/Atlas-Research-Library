---
type: source
kind: webpage
title: "HPE security advisory (AV25-132)"
author: ["Canadian Centre for Cyber Security"]
issued: 2025-03-12
publisher: "Canadian Centre for Cyber Security"
link: "https://www.cyber.gc.ca/en/alerts-advisories/hpe-security-advisory-av25-132"
report-number: "AV25-132"
accessed: 2026-10-19
tier: 3
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# HPE security advisory (AV25-132)

**Provenance.** Government notice linking HPESBCR04828, found while tracing Eclypsium's HPE patch link. The HPE page returned an empty JavaScript shell to both browser and fetch-source; this note explicitly preserves the Cyber Centre's secondary report.

**Who is behind it.** Canada's national cyber-security authority relays HPE's update. It is not the firmware supplier and does not report a patch retest or operator deployment.

## Facts

- The notice says "On March 11, 2025, HPE published security advisories" (body). As of March 12, 2025; repeats HPE, linked as https://support.hpe.com/hpesc/public/docDisplay?docId=hpesbcr04828en_us&docLocale=en_US ; original bulletin content could not be read. ^f1

- The affected XD670 range is "versions prior to BMC v1.19" (product bullet). As of March 12, 2025; repeats HPE. This supplies a reported version boundary, not an independently verified binary release or installation date. ^f2

## Views

- The Cyber Centre recommends applying the necessary updates; no quantified efficacy or timeline for fleet remediation is given. ^v1
