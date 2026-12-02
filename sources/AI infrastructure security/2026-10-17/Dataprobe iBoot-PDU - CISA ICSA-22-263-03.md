---
type: "source"
kind: "article"
title: "Dataprobe iBoot-PDU (Update A)"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2022-09-20"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/ics-advisories/icsa-22-263-03"
report-number: "ICSA-22-263-03"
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

# Dataprobe iBoot-PDU (Update A)

**Provenance.** Government advisory read from its complete helper-extracted page, current Update A revised May 4, 2023. Original publication September 20, 2022; keep the updated and original advisory as one work. Followed from Claroty’s research.

**Who is behind it.** CISA coordinates the disclosure; section 4.4 credits Uri Katz of Claroty. This is a government vulnerability notice, not an incident investigation or an independent exploit demonstration.

## Facts

- The risk evaluation says exploitation “could lead to unauthenticated remote code execution on the Dataprobe iBoot-PDU device” (§3). As of the May 4, 2023 revision; CISA assessment based on reported vulnerabilities. ^f1
- The affected-products line remains “All Versions prior to 1.42.06162022” (§4.1), while Update A recommends “Version 1.43.03312023” (§5). As of May 4, 2023; these are separate advisory fields, not interchangeable thresholds. ^f2
- The update adds five issues to the original seven, including plaintext cloud account storage (§§4.2.8–4.2.12); CISA says a user who reads the relevant file “could compromise other devices connected to the user's cloud” (§4.2.12). As of May 4, 2023; repeats researcher disclosure. No actual credentials are copied here. ^f3
- “No known public exploits specifically target these vulnerabilities” (§5). As of the advisory revision, not an assurance that private exploitation is absent or that none occurred after publication. No physical damage or service outage is documented. ^f4

## Views

- CISA recommends minimizing internet exposure, separating control networks from business networks and disabling unused SNMP (§5). These are risk-reduction recommendations with no measured effectiveness estimate. ^v1
