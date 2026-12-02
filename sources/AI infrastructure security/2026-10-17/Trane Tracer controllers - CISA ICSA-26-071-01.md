---
type: "source"
kind: "article"
title: "Trane Tracer SC, Tracer SC+, and Tracer Concierge"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2026-03-12"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/ics-advisories/icsa-26-071-01"
report-number: "ICSA-26-071-01"
accessed: "2026-10-17"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Datacentre power and cooling management vulnerabilities"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Trane Tracer SC, Tracer SC+, and Tracer Concierge

**Provenance.** Official advisory read through its complete helper-extracted page. Found by following Trane cooling-controller research. This and the later Claroty write-up concern the same vulnerability set, not two independently discovered attacks.

**Who is behind it.** CISA coordinated disclosure, crediting Noam Moshe of Claroty; relies on Trane’s product/remediation information. Government advisory, not an incident or physical-impact test.

## Facts

- CVE-2026-28252 can “gain root-level access to the device” (Vulnerabilities); each affected-product row lists Tracer SC before v4.4_SP7, SC+ before v6.3.2310 and Concierge before v6.3.2310. As of March 12, 2026; official vulnerability assessment. The separately read original research adds an enabled-SSH prerequisite omitted from this brief advisory description. ^f1
- The first three issues have a recommended SC+ fix “version v6.30.2313” (Remediations under CVE-2026-28252/3/4). CVE-2026-28255 instead uses “enhanced cloud security controls”; -28256 uses enhanced security controls communicated to customers (their Remediations). As of March 2026; vendor remedies relayed by CISA. Do not assert one firmware release resolves all five or silently equate v6.3.2310 with v6.30.2313. ^f2
- “No known public exploitation specifically targeting these vulnerabilities has been reported to CISA at this time” (Recommended Practices). As of March 12, 2026; no reported operational outage or equipment destruction. ^f3

## Views

- CISA recommends removing control interfaces from direct internet access, isolating controls from business networks and assessing operational consequences before changes. Its root-access vector is high attack complexity; the unauthenticated DoS vector is low complexity. Neither score quantifies actual facility outage probability. ^v1
