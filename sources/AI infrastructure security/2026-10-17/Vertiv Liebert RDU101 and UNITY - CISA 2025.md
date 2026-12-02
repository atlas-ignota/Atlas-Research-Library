---
type: "source"
kind: "article"
title: "Vertiv Liebert RDU101 and UNITY"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2025-05-20"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/ics-advisories/icsa-25-140-10"
report-number: "ICSA-25-140-10"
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

# Vertiv Liebert RDU101 and UNITY

**Provenance.** CISA advisory read in complete helper-extracted text; found through Claroty’s later research article.

**Who is behind it.** CISA credits Vera Mens of Claroty Team82. Government coordinated-disclosure assessment, not a real-world incident report.

## Facts

- The affected rows are “Liebert RDU101: Versions 1.9.0.0 and prior” and “Liebert IS-UNITY: Versions 8.4.1.0 and prior” (§3.1). As of May 20, 2025; CISA/vendor vulnerability scope. ^f1
- CVE-2025-46412 allows bypass of improperly protected webserver functions; CVE-2025-41426 is a stack overflow that “could allow an attacker to cause a denial-of-service condition or achieve remote code execution” (§2; details §3.2). As of May 2025; advisory assessment. This is not proof of physical damage. ^f2
- CISA relays “Update Liebert RDU101 to v1.9.1.2_0000001” and “Update IS-UNITY to v8.4.3.1_00160” (§4). As of May 2025; vendor recommendations, not measured customer deployment. ^f3
- “No known public exploitation specifically targeting these vulnerabilities has been reported to CISA at this time” (§4). As of May 20, 2025; lack of reports to CISA, not a retrospective absence claim. ^f4

## Views

- CISA recommends preventing direct internet access, isolating controls from business networks, and assessing operational impacts before defensive changes (§4). ^v1
