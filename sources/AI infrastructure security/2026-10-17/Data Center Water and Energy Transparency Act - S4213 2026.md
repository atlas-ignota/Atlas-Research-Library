---
type: "source"
kind: "legislation"
title: "Data Center Water and Energy Transparency Act of 2026 (S.4213, introduced)"
author: ["United States Congress"]
issued: "2026-03-25"
publisher: "U.S. Government Publishing Office"
link: "https://www.govinfo.gov/content/pkg/BILLS-119s4213is/html/BILLS-119s4213is.htm"
report-number: "S.4213, 119th Congress, IS"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Data-centre registers, discovery and coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Data Center Water and Energy Transparency Act of 2026 (S.4213, introduced)

## Provenance
Official introduced bill, read §§1–4 in full from GPO HTML. Senate introduction date and referral come from that document, not memory. Full text: Data Center Water and Energy Transparency Act - S4213 2026 - Full text. H.R.9825 is a reported House companion lead; its full text was read by the parallel reader but this note's quotes are from S.4213.

## Who is behind it
Senator Durbin's legislative proposal, referred to Energy and Natural Resources. Sponsors advocate disclosure and environmental/resource planning; a proposal is not evidence of implementation.

## Facts
- Existing sites qualify at "peak demand of not less than 25 megawatts" (§3(a)(1)(A)): **25,000 kW site peak electrical demand**, not installed IT power. Annual reports start within one year of enactment and cover the previous calendar year. No calendar first reporting year exists while enactment remains unestablished. Original proposal as introduced 2026-03-25. As of the identified edition (read 2026-10-17). ^f1
- Reports identify monthly energy/water use, behind-the-meter generation method, water sources, annual PUE/WUE and at least five years' projections (§3(a)). The defined energy unit is "kilowatt-hours" (§2(3)); no explicit address/coordinates field appears in the enumerated requirements. Original proposed schema. As of the identified edition (read 2026-10-17). ^f2
- New/expanded sites also report projected sources, use and efficiency. §3(b)(1)(A) literally says "projected energy use of not less than 25 megawatts"; that energy/power dimensional mismatch should not be silently rewritten as 25 MWh. Original wording. As of the identified edition (read 2026-10-17). ^f3
- States collect facility reports, with joint EPA/DOE/USDA fallback where a state lacks a programme (§3(a)(2)); affected local governments obtain reports "on request" (§3(a)(3),b(3)). State-to-federal summaries "only include anonymized and aggregated information" (§3(c)(1)(B)). Original proposed access architecture. As of the identified edition (read 2026-10-17). ^f4
- Federal public reports contain regional total use, impacts and projections, and "does not include any information that the Administrator and the Secretaries jointly determine is proprietary" (§3(c)(2)(C)). Individual source reports and public outputs have different access rules. Original proposal. As of the identified edition (read 2026-10-17). ^f5

## Views
- The bill would enable planning and scrutiny of resource impacts; it supplies no tested claim about identifying undeclared AI facilities. ^v1

## Summary
S.4213 would collect site-level annual resource information through states or a federal fallback. Its 25 MW screen uses peak facility demand, and it expressly includes behind-the-meter generation and prospective projects. Affected local governments would receive reports on request, but the national public product would remain aggregate and omit proprietary information. The national schema does not itself enumerate a public facility name/address list. This distinction matters for compute-location research: collection by authorities can be materially more detailed than information released publicly. Reporting would begin relative to enactment, not on a fixed date in 2026. The source is retained as an introduced proposal, with its unusual MW phrasing for prospective energy use left explicit.

## Key numbers
- 25,000 kW peak-demand screen; annual first report within one year of enactment; ≥5-year projections (§3).

## Methods and limits
Introduced text read, not later amendments or enactment. No implementation or detection result. Companion-bill status should be checked independently before combining versions.
