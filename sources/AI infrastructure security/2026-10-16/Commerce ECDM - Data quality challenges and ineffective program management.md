---
type: "source"
kind: "report"
title: "Data Quality Challenges and Ineffective Program Management Hinder the Department’s Enterprise Cybersecurity Capabilities"
author: ["U.S. Department of Commerce Office of Inspector General"]
issued: "2024-12-17"
publisher: "U.S. Department of Commerce Office of Inspector General"
link: "https://www.oig.doc.gov/wp-content/OIGPublications/OIG-25-006-A_Final_Report.pdf"
report-number: "OIG-25-006-A"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Data Quality Challenges and Ineffective Program Management Hinder the Department’s Enterprise Cybersecurity Capabilities

**Provenance.** Original federal audit OIG-25-006-A, found through OIG asset-inventory completeness searches. Read the cover, findings I–II and Appendix A in the official PDF. Commerce ECDM data quality audit - Full text preserves the report; this note concentrates on inventory/association and validation evidence.

**Who is behind it.** Commerce's independent Office of Inspector General audits the Department's Enterprise Continuous Diagnostics and Mitigation program, operated with NIST. Audit findings are original testing and document analysis; agency official records remain the reference denominator, rather than a physical census of every device.

## Facts

- Against the April 2024 official FISMA system inventory, "Only 23 percent (69 of 303)" systems had hardware assets associated in ECDM (p.5). Only 5/32 high-impact systems and 4/40 high-value assets had associations. Original audit test across ten bureau reporting groups; **these are system-association coverage figures, not device recall or dependency-edge recall**. ^f1
- The audit says NOAA, hosting "approximately 30 percent" of departmental IT assets, supplied no asset-management data (p.8). That estimate is the report's agency-level context, not an auditor-discovered count of missing devices. Original audit finding about absent integration; inventory-share estimate not independently censused. ^f2
- Automated reporting let CISA see "about 45 percent" of departmental assets per fiscal quarter on average (p.9). Internal data and external dashboards differed; some transmission faults were fixed after auditor notification. Original reconciliation test, not proof that the department itself discovered only 45% of devices. ^f3
- A vulnerability marked resolved remained exploitable: validation occurred "on a single computer" instead of across the entire system (p.11). Original follow-up exploitation during the audit, illustrating a scope failure after nominal remediation. The report does not provide a complete attack-path sensitivity test. ^f4

## Views

- Commerce OIG concludes that ECDM cannot yet supply reliable departmental risk analysis and recommends oversight of data collection, tagging, reporting and end-to-end testing. Reasoning comes from discrepancies between internal records, required fields, system inventory and reporting outputs (pp.5–11). No statistical confidence interval is given. ^v1
- NIST's technical response states that the p.11 vulnerability-remediation finding had subsequently been completed and verified (Appendix D, technical comments, General Comments). This is management's later assertion; the public report does not supply a subsequent all-system retest result. NIST also disputes aspects of the change/logging findings; OIG explains why it retained them in its response summary (p.20). ^v2

## Summary

This audit tests an operational government inventory/telemetry integration program against its intended security functions. The strongest directly relevant result concerns the association between hardware and authorized information systems. Most reference systems, including critical ones, lacked hardware associations, which limits use of the data for response prioritization even if some individual devices are visible.

Separate tests found missing bureau feeds, missing scan/configuration fields and inconsistencies between internally held records and CISA-facing outputs. Those are distinct failure mechanisms. Neither a polished dashboard nor an internal device count established completeness of the information available to a responder. The reopened vulnerability is an especially concrete example: checking one host did not validate system-wide remediation.

## Key numbers

- 69/303 systems associated with hardware, including 5/32 high-impact and 4/40 HVAs (p.5; ^f1).
- Approximately 45% of departmental assets visible in automated quarterly CISA reporting (p.9; ^f3).
- Audit October 2023–October 2024; April 2024 association snapshot and May 2024 integration tests (Appendix A). These dates are not discovery observation/convergence times.

## Methods and limits

Official FISMA inventory supplied the system denominator; audit testing covered ten reporting groups representing thirteen bureaus (Appendix A). No independently complete device or live-dependency graph, discovery precision/recall, or time-to-complete-inventory metric is supplied. This report quantifies record/integration incompleteness and a failed validation boundary.
