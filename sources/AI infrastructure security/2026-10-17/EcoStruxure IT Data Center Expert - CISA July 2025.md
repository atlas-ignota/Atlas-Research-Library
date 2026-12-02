---
type: "source"
kind: "article"
title: "Schneider Electric EcoStruxture IT Data Center Expert"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2025-07-22"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/ics-advisories/icsa-25-203-06"
report-number: "ICSA-25-203-06"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre power and cooling management vulnerabilities"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Schneider Electric EcoStruxture IT Data Center Expert

**Provenance.** Complete CISA advisory text read through fetch-source. The frontmatter preserves CISA’s displayed “EcoStruxture” title typo; the product is EcoStruxure IT Data Center Expert. CISA calls this a republication of Schneider CPCERT SEVD-2025-189-01.

**Who is behind it.** Government disclosure notice based on Schneider’s advisory; credits Jaggar Henry and Jim Becher of KoreLogic. CISA is not reporting an attack or independently measuring control effects.

## Facts

- Affected product is “EcoStruxure IT Data Center Expert: Versions v8.3 and prior” (§3.1); “Version 9.0” includes fixes (§4). As of July 22, 2025; vendor scope/remediation relayed by CISA. ^f1
- CVE-2025-50121 can cause unauthenticated RCE through an enabled HTTP web interface; the crucial qualifier is “HTTP is disabled by default” (§3.2.1). As of July 2025; advisory assessment. A vulnerable version alone does not establish this path is enabled. ^f2
- CVE-2025-50122 concerns discovery of a root password after reverse engineering its generation algorithm “with access to installation or upgrade artifacts” (§3.2.2). As of July 2025; advisory prerequisite. No password is copied in this note. ^f3
- Other issues require different privileges: code injection uses “a privileged account” via a console (§3.2.3); the XML issue uses “an application account” (§3.2.6). As of July 2025; advisory assessment. Do not combine all six issues into one unauthenticated internet attack. ^f4
- “No known public exploitation specifically targeting these vulnerabilities has been reported to CISA at this time” (§4). As of July 2025; no documented outage or equipment damage here. ^f5

## Views

- CISA assesses possible operational disruption and data access (§2), recommends version 9.0 or hardening under Schneider’s Security Handbook, and recommends isolating control networks (§4). It supplies no estimate of how many power/cooling endpoints a particular deployment can command. ^v1

## Summary

The notice covers six vulnerabilities in a data-centre infrastructure-management product. It is particularly useful because its detail prevents a single alarming CVSS score from obscuring attack prerequisites. The maximum CVSS v3.1 score, 10.0 for CVE-2025-50121, concerns the HTTP interface when an operator enables it; HTTP is disabled by default. Separate weaknesses involve root-password generation, privileged console input, request forgery, privilege management and XML processing. Some require console or application access.

CISA’s overall risk statement is disruption and system-data access. It does not demonstrate an adversary issuing chiller or UPS commands, and it does not quantify control authority, reachable device counts, physical damage or customer outages. Its wording for the SSRF issue refers to remote code execution despite a vector with availability impact none; that inconsistency is retained as advisory language, not independently resolved here. Schneider’s version 9.0 is the reported fix, with interim hardening guidance for users who do not upgrade.

## Key numbers

- Six vulnerability entries, §§3.2.1–3.2.6; highest CVSS v3.1 10.0 / v4 9.5 (§3.2.1).
- Affected v8.3 and prior; fixed 9.0 (§§3.1,4).

## Methods and limits

- Coordinated advisory, not an exploitation paper; installation defaults and privileges are material.
- Actual DCE permissions and the facility’s downstream management topology require operator evidence.
