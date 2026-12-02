---
type: "source"
kind: "report"
title: "Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents"
coverage-year: 2022
author: ["North American Electric Reliability Corporation"]
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/who-we-are/legal--regulatory/filings--orders/nerc-filings-to-ferc/2023/2022_cip-008-6_annual_report.pdf"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-grid cyber incident reporting and observed impacts"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
issued: "2023-03-20"
report-number: "FERC Docket RM18-2-000"
status: unreviewed
standing: noncanonical
---

# Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents — Calendar 2022

**Provenance.** Original anonymized NERC/E-ISAC filing to FERC in RM18-2-000, read in full by the delegated reader. Public PDF downloaded and verified. Full-text transcription is wanted; this pass retains its link and source notes.

**Who is behind it.** NERC is the ERO and E-ISAC operator. It summarizes entity reports about its own reporting program; independent logs and identifying asset details are not public.

## Facts
- Entities "submitted eight CIP-008-6 reports" for calendar 2022 (printed p.4): four WECC, two MRO and two Texas RE. Original received-report compilation, issued March 20, 2023. ^f1
- A vendor providing backup SCADA monitoring for two wind sites suffered "outages to email, phone, and access to SCADA" (p.4). Another vendor's ISP denial of service degraded renewable forecasts. NERC repeats reporting entities' vendor accounts; no raw forensic records independently read. ^f2
- The filing describes loss of visibility into EACMS/PACS, with cause unresolved, and a successful EACMS exploit permitting firewall-rule changes and administrator-account creation (p.5). Short exact fragment: "change several firewall rules". These are actual effects on defensive/supporting assets reported to NERC, not just blocked probes. ^f3
- NERC reports no successful BES Cyber System compromise or impact to "reliable operations" in these reports (pp.5–6). This is a narrower asset/outcome statement than no cybersecurity harm anywhere. Original assessment for calendar 2022. ^f4

## Views
- NERC emphasizes third-party exposure and reviewing incident classification/reporting (pp.5–7). The cases motivate vigilance but do not supply a causal control-effect estimate. ^v1

## Summary
The eight reports include malware, third-party compromises, a remote gate-opening attempt and an incident with an unknown vector. Some attacks affected supporting or defensive systems even though none was reported to compromise a BES Cyber System or impair reliable bulk-system operation. Particularly relevant cases concern a backup-SCADA vendor's service loss, degraded forecasting from a vendor ISP denial of service, lost security-system visibility, and attacker changes to an electronic access-control/monitoring system.

These distinctions matter when using a zero-impact headline. The filing does not say every attempt failed at every asset. It says the reports did not produce the specified BES/BPS outcome. The later 2024 filing retrospectively categorizes all sixteen reports received during 2021–2024 as outside the capitalized Reportable Cyber Security Incident category. The public 2022 narrative does not identify the impact-category applicability of the successfully compromised EACMS, so its classification cannot be independently reconciled with the glossary definition from this anonymized description alone.

The report is strongest as evidence of received reports and described mechanisms, weaker as evidence of the underlying prevalence. Mandatory reporting still depends on scope, detection, entity judgment and submission.

## Key numbers
- Eight reports; regional distribution 4/2/2: p.4, f1.
- Two wind sites served by the backup-SCADA vendor: p.4, f2.

## Methods and limits
Anonymized administrative reports; no independently observed attack denominator. Some compromise details and causation remain uncertain. Supporting-system effects, security-system effects and load loss are distinct. Do not label all eight failed attacks or infer customer outages.
