---
type: source
kind: report
title: "Water/Wastewater Asset Management Plan — Village of Clayton"
author: ["Development Authority of the North Country"]
issued: 2026
publisher: "Village of Clayton"
link: "https://www.villageofclaytonny.gov/wp-content/uploads/2026/03/Clayton-Asset-Management-Plan-Update-2025-Final.pdf"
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

# Water/Wastewater Asset Management Plan — Village of Clayton

**Provenance.** Municipal asset plan, cover dated February 2026, found through searches for small-utility control-system replacement cycles. Root read the introduction, inventory methodology and §3.2 recommendations; a parallel reader inspected the same material. Browser metadata incorrectly names Carthage; the cover and body identify Clayton. Full text wanted for the inventory and its annual revisions. On 2026-10-12 the full-text pass checked f1–f4 and v1 against the PDF (fetched directly from the link). The main report is printed pp. 1–24, followed by Appendices A–C (asset inventory, PM schedules and the state financial report), which were omitted from the full text as raw data. All quotes match. Corrections: page anchors were added to f2–f4 and v1 (§3.2 is pp.16–17). f3's caveat now records that Table 7 (p.13) gives the West Union transducer −8 years remaining, not −5. f4 was reworded because "until system failure" is the plan's own recommendation after consulting the vendor, not the vendor's words. Full text: Water-Wastewater Asset Management Plan - Village of Clayton 2026 - Full text.

**Who is behind it.** Development Authority of the North Country, contracted by the village for asset and financial planning. Uses operator records, facility review and professional judgment. Vendor advice informs retention decisions; no independent cybersecurity assessment is reported.

## Facts

- The plan covers a water population of 2,079 and estimated sewer population of 2,448 (p.1); inventory contains 1,367 assets of all kinds, with lives based on "professional judgement" (§2.2, p.3). As of the February 2026 edition; original local inventory, not 1,367 OT devices. ^f1
- Control panels and SCADA communications receive 15-year planning lives (§3.2, West Union Street Lift Station, p.16, and Communication Upgrades, p.17): "control panels at 15 years." Same edition; original planning assumptions, not measured failure distributions. ^f2
- The plan reports West Union controls/transducer five years beyond estimated life; a $96,000 whole-station replacement was "deferred in FY2024" (§3.2, West Union Street Lift Station, p.17) because of loan repayment and operating costs, with FY2027 replacement conditional on reserves. Same edition; original municipal history. The narrative's five-year figure conflicts with Table 7 (p.13), which lists the West Union level transducer as purchased 2003 with a 15-year life and −8 years remaining; the narrative figure was probably carried over from an earlier edition. ^f3
- LS-1A telemetry installed in 2006 had a $17,000 FYE2023 replacement allocation (§3.2, Communication Upgrades, p.17; Table 7, p.13, lists it at 15-year life, −5 years remaining). After consulting the service vendor, which judged the system comparable to newer ones and said newer equipment is readily available, the plan instead recommends retention "until system failure" (same subsection, p.17). Same edition; original plan reporting vendor advice, not a tested replacement-time guarantee. ^f4

## Views

- The authority treats equipment lives as planning guides, adjusted for condition, usage and maintenance (§2.2, p.4). It recommends retaining the telemetry on vendor advice but replacing the over-life lift station when reserves permit (§3.2, pp.16–17). No quantitative confidence stated. ^v1

## Summary

Clayton illustrates two different reasons for old controls remaining in service at a small utility. One is financial deferral: station-level renewal competes with existing debt and operating expenditure. The other is a deliberate condition-based decision: working telemetry exceeds its nominal planning life, yet the vendor advises retention because replacement equipment remains available. The second case provides no evidence that the equipment is unpatchable or that replacing it must take years.

The plan also separates control electronics from the surrounding plant. Control panels and communication equipment receive fifteen-year planning lives, while the lift station's pumps receive twenty years. A complete station replacement therefore should not be read as the price or interval for replacing one PLC. The inventory spans buildings, pipes, valves and other assets as well as controls; its total cannot supply an OT denominator.

Annual planning captures the point where a nominal lifecycle meets actual spending decisions. It supports the proposition that some control renewal can be delayed into later budgets, but supplies no patch inventory, support-status classification or representative rate of deferral. The narrative contains some figures carried from earlier decisions, so dates attached to individual assets should be checked before constructing a present-day age distribution.

## Key numbers

- Water/sewer populations: 2,079/~2,448 (p.1; matches f1).
- All-asset inventory: 1,367 (§2.2, p.3; f1).
- Controls/telemetry planning life: 15 years (§3.2, pp.16–17, named subsections in f2).
- Whole-station replacement: $96,000; telemetry allocation: $17,000 (§3.2, p.17, named subsections in f3–f4).

## Methods and limits

Local asset records and financial reports; useful lives use professional judgment (§2.2). Read relevant narrative sections, not every inventory row. No national extrapolation, cybersecurity patchability test or observed vendor emergency-response time. Named §3.2 subsections provide anchors independent of the extractor's ambiguous header/page transitions.
