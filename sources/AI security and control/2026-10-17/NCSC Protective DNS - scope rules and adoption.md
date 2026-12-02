---
type: source
kind: webpage
title: "Protective Domain Name Service (PDNS)"
author: ["National Cyber Security Centre"]
issued: 2017-08-17
publisher: "National Cyber Security Centre"
link: "https://www.ncsc.gov.uk/information/pdns"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Blocking errors, appeals and service restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
license: "Open Government Licence v3.0 (NCSC text; excludes third-party material and logos)"
---

# Protective Domain Name Service (PDNS)

**Provenance.** Official service page, entire substantive description read October 17, 2026. Page shows last review September 17, 2024, despite current supplier/roaming descriptions; preserve it as an accessed living page, not an unchanged 2017 specification.

**Who is behind it.** NCSC service owner; current page names Cloudflare and Accenture as implementers. It describes design and claimed safeguards, not independently measured effectiveness.

## Facts

- PDNS is a "recursive DNS resolver" preventing access to known-malicious domains (opening). Cabinet Office has "mandated for use by central government departments"; other eligible organizations may choose it (About). Original service description as accessed October 17, 2026, not a national mandate on all ISPs. ^f1
- Response-modification rules are codified in a "Response Policy Zone (RPZ)"; inputs include commercial, internal and open sources (How PDNS works). Original operational design, not a published evidence dossier for each domain. ^f2
- NCSC states "We review our rules" to avoid blocking legitimate sites (How PDNS works). Original claimed preventive review; no false-positive rate, reviewer independence or adjudicated complaint count supplied. ^f3

## Views

- NCSC presents resolver blocking and data logs as mechanisms for preventing malware communication and supporting remediation. Its claimed benefits do not establish how many infections or losses were prevented. ^v1

## Summary

PDNS is a government-provided recursive resolver service. Participating systems send DNS requests through it, allowing the service to withhold or modify answers for known-malicious domains using a curated response-policy database. The page says central government departments are mandated by Cabinet Office to use it; its wider availability to eligible organizations does not make it an internet-wide blocking power.

NCSC describes inputs from commercial, internal and public intelligence, rule review to reduce accidental blocking and dashboards/logging to help organizations remediate problems. Current roaming capability uses encrypted DNS-over-HTTPS to direct supported off-network devices through PDNS. Its operational reach therefore depends on device and resolver configuration as well as formal adoption.

This is a living description with supplier information different from older annual reports, which named Nominet. It does not provide a per-domain evidentiary standard, an independent appeals regime, a measured false-positive rate or statutory direction records. The useful evidence is the deployed mechanism and adoption channel; its safety and effectiveness claims need the annual output series and independent evidence where available.

## Key numbers

No annual block, unique-domain, appeal or erroneous-block count in the retained service-page facts.

## Methods and limits

Living service documentation accessed 2026; displayed review date 2024. Rule review is claimed, not an audited error-rate result. Authority over departmental adoption differs from power over access providers.
