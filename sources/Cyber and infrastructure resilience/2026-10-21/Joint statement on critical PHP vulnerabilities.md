---
type: source
kind: webpage
title: "Joint statement on critical PHP vulnerabilities"
author: ["European Commission (DG CNECT)","ENISA","CERT-EU","Europol EC3","CSIRTs network"]
issued: 2026-10-21
publisher: "ENISA"
link: "https://www.enisa.europa.eu/news/joint-statement-on-critical-php-vulnerabilities"
accessed: 2026-10-21
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Joint statement on critical PHP vulnerabilities

## Provenance
Joint public-agency statement hosted by ENISA, imported from the October 21 Escher dot draft. Read the original statement through EU Policy in the helper text and checked both quoted facts; the earlier scout's access failure did not recur. Bibliography is page-derived; no DOI or arXiv identifier is stated.

## Who is behind it
EU cybersecurity and policy institutions issuing an urgent advisory. They have operational authority but supply no recipient-level remediation evaluation. The policy section also promotes regulatory reporting.

## Facts
- The statement says the PHP team "issued updates on 21 October 2026 at 13:40 UTC" (unheaded advisory, second paragraph). As of October 21, 2026; repeats the [PHP release record](https://www.php.net/archive/2026.php#2026-10-21-5). That original entry was read and corroborates the release date and versions, but not this precise time in the inspected text. ^f1
- The named institutions jointly "advise organisations to take immediate action" on the two vulnerabilities (unheaded advisory, opening paragraph). As of October 21, 2026; original evidence of their public response. ^f2

## Views
- The agencies recommend inventorying PHP applications, coordinating with providers, updating exposed systems first and considering temporary isolation where immediate remediation is infeasible (unheaded operational advice). The recommendations are not accompanied by measured uptake or effectiveness. ^v1

## Summary
The statement records a coordinated institutional response to the PHP release. It directs organisations toward inventory, provider coordination and urgent remediation, and warns that PHP can be embedded in products that do not visibly depend on it. Its publication establishes that advice was issued, without showing how widely it reached responsible operators or whether they completed updates. The reported release clock conflicts with CERT-EU's advisory; both accounts are preserved separately.

## Key numbers
- 13:40 UTC on October 21, 2026: issuance time reported here (unheaded advisory, second paragraph; f1); not independently established.

## Methods and limits
Short agency advisory, not an incident investigation or deployment survey. [[CERT-EU - Critical vulnerabilities in PHP]] gives 13:30 UTC for the release; [[PHP security release - Maintainer bottlenecks and disclosure]] describes a planned 14:00 UTC release. These are separate source claims and endpoints. Linked software inventories were not inspected. The EU Policy section was read, but its legal dates and applicability were not independently assessed or imported as legal findings.
