---
type: "source"
kind: "webpage"
title: "CRA Single Reporting Platform"
author: ["Bundesamt für Sicherheit in der Informationstechnik (BSI)"]
publisher: "Bundesamt für Sicherheit in der Informationstechnik (BSI)"
link: "https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Cyber_Resilience_Act/Single_Reporting_Platform-CRA/single_reporting_platform-cra_node.html"
accessed: "2026-10-18"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cyber Resilience Act reporting implementation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CRA Single Reporting Platform: BSI guidance

## Provenance
German BSI operational page, reached through the agency's original 11 September press release (https://www.bsi.bund.de/dok/1207760); read the current German body on 18 October. No visible publication date on the guidance; issued omitted. English paraphrases are this lane's translations.

## Who is behind it
BSI houses Germany's coordinating CERT-Bund and CRA market-surveillance function. Primary national workflow guidance, not a filing-volume record.

## Facts
- Proof-of-concept code and port scans alone do not establish active exploitation: "Proof-of-Concept-Code oder Portscans sind nicht ausreichend" (Begriffsdefinition). As of access; BSI interpretation of CRA thresholds. ^f1
- In an SRP outage BSI requests the mandatory report by email to CERT-Bund: "per E-Mail" (outage FAQ). As of access; national fallback instruction. ENISA Q25 also requires later SRP submission after restoration. ^f2
- CRA reports cannot currently use the BSI portal: "Nein" (BSI-Portal FAQ). As of access; original routing instruction. A dual NIS2/CRA case currently needs both routes; the Digital Omnibus simplification is described conditionally. ^f3

## Views
- BSI recommends reliable backup coverage by at least two people; PSIRT and corporate CSIRT work may share staff where appropriate (staffing FAQs). ^v1

## Summary
BSI explains event thresholds, staged reporting, representative roles and fallback arrangements. It distinguishes an attack on a manufacturer's business from a product-security incident, using update and signing-key compromise as examples of product effects. Its portal and dual-reporting FAQs prevent a proposed simplification from being treated as current law.

## Key numbers
- The opening identifies 11 September 2026 as the reporting start; no filings received or response-time totals appear.

## Methods and limits
Documentation review; no email or form submission. Native German quotations preserve punctuation in the helper extraction. Proposed Digital Omnibus provisions are not recorded as enacted changes.
