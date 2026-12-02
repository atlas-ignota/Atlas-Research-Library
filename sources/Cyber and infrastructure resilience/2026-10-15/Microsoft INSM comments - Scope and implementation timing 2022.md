---
type: source
kind: report
title: "Comments of Microsoft Corporation on Internal Network Security Monitoring for High and Medium Impact Bulk Electric System Cyber Systems"
author: ["Microsoft Corporation","Reifsteck, Kevin"]
issued: 2022-03-25
publisher: "Federal Energy Regulatory Commission eLibrary"
link: "https://elibrary.ferc.gov/eLibrary/filelist?accession_number=20220328-5017"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power internal network monitoring standards"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Comments of Microsoft Corporation on Internal Network Security Monitoring for High and Medium Impact Bulk Electric System Cyber Systems

**Provenance.** Original 12-page comment signed March 25 and filed March 28, 2022 in RM22-3-000. Retrieved via the public eLibrary API; read scope, system changes, staffing and timing passages. Found backward from Order 887's vendor citations.

**Who is behind it.** Kevin Reifsteck, Microsoft's Director for Critical Infrastructure Protection, submits a security/cloud vendor perspective. Microsoft sells Defender for IoT and cloud/SIEM services promoted in the filing. Claims about deployment and low relative cost are vendor assertions without an independent sample or performance study.

## Facts

- Microsoft recommends "a minimum of two years" for compliance because utilities budget annually and shutdowns are "typically spaced from 12 to 18 months apart" (p. 10). After networking changes, it says deployment "can usually be completed within weeks" (p. 10). As of March 25, 2022; original vendor timetable judgment based on customer experience, not measured national delivery times. ^f1
- The filing explicitly supports high/medium INSM and low-impact coverage to the "maximum extent practicable" (p. 1), while allowing staggered timing (p. 11). As of March 25, 2022; original policy position. ^f2

## Views

- Microsoft identifies managed-switch replacement, OEM approval, switch mirroring/taps, network loading, aggregation and trained responders as practical prerequisites (pp. 7–10). It favors cloud connectivity and cloud SIEM to reduce maintenance resources (pp. 2,5–6,9), a recommendation aligned with its commercial interests. ^v1
- It argues that simultaneous exploitation of common components across individually low-impact wind/solar plants could remove a substantial generation block (p. 11). This is a correlated-risk scenario, not an observed event in this filing. ^v2

## Summary
Microsoft supports a wider monitoring perimeter than the utility coalition while acknowledging that installation speed is determined by ordinary infrastructure constraints. Its distinction between weeks to deploy a solution after network changes and at least two years to achieve compliance is particularly useful: the end-to-end schedule includes funding cycles, OEM coordination, network upgrades, planned outages and trained operators.

The comment also resists treating each low-impact facility in isolation. Common components and shared vulnerabilities can link many nominally small plants, creating aggregate consequences. Microsoft would therefore extend monitoring broadly with phased deadlines when needed. It does not provide a dollar budget, a measured detection improvement or a field restoration endpoint.

Vendors may be champions of a mandate but are not necessarily champions of the same engineering architecture. Microsoft's favored solution emphasizes cloud-enabled detection and response; a survivability program requires independently trustworthy protection and restoration when ordinary digital systems are hostile. The transferable evidence is the adoption mechanism and the planning prerequisites, not a validation of that stronger target.

## Key numbers

- Minimum two-year compliance recommendation; typical 12–18-month shutdown spacing; weeks after networking changes (p. 10).
- No original dollar estimate or independent efficacy dataset.

## Methods and limits
Vendor experience and technical argument. Data-center deployments do not establish feasibility across all utility OT architectures. Do not collapse physical deployment time, outage wait, procurement and regulatory compliance into one clock.
