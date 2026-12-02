---
type: source
kind: report
title: "Technical Memorandum 14.1: Non-Confidential SCADA Master Plan Summary"
author: ["Carollo Engineers"]
issued: 2026
publisher: "City of San Bernardino Municipal Water Department"
link: "https://sbmwd.org/DocumentCenter/View/9353/SCADA-Master-Plan-"
report-number: "Technical Memorandum 14.1"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Installed OT patchability and replacement cycles"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Technical Memorandum 14.1: Non-Confidential SCADA Master Plan Summary

**Provenance.** Public August 2026 summary, signed August 12 by Mark Seal of Carollo. Found through the utility's [Engineering Reports and Plans page](https://sbmwd.org/196/Engineering-Reports-and-Plans), whose link worked when direct PDF opens failed. Root and parallel reader read the 12-page summary. Cover labels it FINAL; body headers label it DRAFT. Full text wanted to preserve and audit the inconsistent tables. On 2026-10-12 the full-text pass checked f1–f4 and v1 against the PDF (fetched directly from the link, 12 pages); all quotes, tables and pages match, with no corrections needed. These are near the other division's asset total, and the printed risk percentages and §2.1.1's 7.1%/1.0% fit those swapped bases, which suggests the risk rows are transposed between divisions; this is inference, not the report's statement. Full text: Non-Confidential SCADA Master Plan Summary - San Bernardino 2026 - Full text.

**Who is behind it.** Carollo, an engineering consultant preparing the municipal utility's modernization plan. Original local assessment, with a procurement/planning interest in renewal. The public summary omits detailed condition-assessment and remaining-useful-life methods; broader modernization benefits are recommendations rather than measured outcomes.

## Facts

- Scope is 87 facilities and "2,031 combined assets across WR and WU divisions" (Table 1, p.1). As of August 2026; original local instrumentation-and-controls assessment, not a national installed-base sample. ^f1
- Wastewater: 607 of 913 assessed assets, 66.5%, have RUL "less than 10 years" (§2.1/Table 2, p.2; p.3). Same date; original assessment. This internally consistent number measures estimated remaining life, not current age or patch availability. ^f2
- Water figures conflict: Table 2 and p.3 list 1,030/1,118 with 82.1%, while p.2 says approximately 92%. Same date; original report. Risk-category rows also fail to reconcile with their listed division totals. ^f3
- Proposed investment is $84 million over "FY 2026/27 – FY 2035/36" (Table 1, p.1; §4, pp.6–7), with annual allocations approximately $3.8–11.4 million (§4.3, p.7). Same date; original roadmap estimate, not demonstrated funding authorization or completion. ^f4

## Views

- Carollo favors foundational SCADA, communications, cybersecurity and instrumentation work before facility deployments, prioritized by age, criticality, obsolescence, maintainability and consequences (§§2,4). No quantitative confidence; a proposed sequence rather than evidence that interim protection must wait ten years. ^v1

## Summary

The public plan provides a rare local denominator for an instrumentation-and-controls renewal claim. Its wastewater result is internally consistent across narrative and table: roughly two thirds of that division's assessed assets have under ten years of estimated remaining life. The water-side result requires correction before use, because the count ratio and printed percentage disagree.

The roadmap also distinguishes organization-wide foundations from site work. Modernization includes communications, security architecture, control platforms, instrumentation and operator facilities. Its eighty-four-million-dollar estimate consequently should not be converted into a price for replacing a PLC, or divided by assessed assets as if every dollar bought a field device. The ten-year horizon is a program sequence and capital-planning interval, rather than the lifespan of each component.

The summary gives no device-level patch tests, vendor-support inventory or definition proving that supportability is numerically included in its life estimates. The planning horizon demonstrates the scale of proposed renewal, while leaving the fraction that cannot receive near-term protection unresolved.

This local assessment also concerns a multi-facility department, not a representative sample of small water systems. Its useful contribution is an auditable example and a lead to the detailed master-plan methodology.

## Key numbers

- 87 facilities; 2,031 assets split 1,118 water and 913 wastewater (Tables 1–2; f1–f3).
- Wastewater RUL<10 years: 607/913 = 66.5% (Table 2/p.3; f2).
- Water: stated 1,030/1,118; printed 82.1% versus approximately 92% elsewhere; count arithmetic 92.1% is Library calculation (f3).
- $84 million proposed over ten fiscal years; $3.8–11.4 million/year (§4.3; f4). These funds cover broader modernization.

## Methods and limits

Local condition assessment and risk-prioritized roadmap; detailed RUL calculation absent. Water risk percentages are withheld because counts and totals conflict. No national extrapolation, underlying detailed master-plan reproduction, verified adoption or actual completion. Edition labels also conflict.
