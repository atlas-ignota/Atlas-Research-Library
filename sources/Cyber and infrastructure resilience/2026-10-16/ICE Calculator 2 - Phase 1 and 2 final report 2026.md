---
type: "source"
kind: "report"
title: "ICE Calculator 2: Final Report for Phase 1 and 2 of the National Initiative to Update the Interruption Cost Estimate (ICE) Calculator"
author: ["Larsen, Peter H.", "Carney, Kyle", "Eto, Joseph H.", "Jiang, George", "Joshi, Dhawal", "LaCommare, Kristina H.", "Peterson, Ridge", "Ramee, Chris", "Smith, Anna-Elise"]
issued: 2026-02
publisher: "Lawrence Berkeley National Laboratory"
link: "https://eta-publications.lbl.gov/sites/default/files/2026-03/ice-calculator2_phase_ii_final_report.pdf"
accessed: 2026-10-16
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Economic and health costs of power outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ICE Calculator 2: Final Report for Phase 1 and 2 of the National Initiative to Update the Interruption Cost Estimate (ICE) Calculator

**Provenance.** Original technical report, read in the February 2026 edition: executive summary, survey design, damage-function methods, caveats and Appendix E. Found through Berkeley Lab's cost-of-interruptions programme. Table ES-3 was checked visually against PDF page 17.

**Who is behind it.** Berkeley Lab and Resource Innovations designed the surveys and econometric models. Participating utilities funded the work, reviewed instruments and the report, and helped recruit customers; their investment cases can benefit from high estimated avoided costs. DOE supported the initiative; the advisory committee includes regulators and consumer advocates. The report describes statistical validation and independent expert review of Phase 1.

## Facts

- The valuation scenarios stop at one day: "sustained interruptions lasting up to 24 hours" (p.xi). As of February 2026; original survey design, U.S. utility customers. The three-day question asks about behavior, not willingness to pay or direct cost (p.10). It does not extend the monetary damage function. ^f1
- Table ES-3's "Cost per Event" column gives residential costs of $10.91, $26.62 and $56.66 for 2, 8 and 24 hours; non-residential costs are $3,571, $7,708 and $13,878, respectively (p.xiv, 2025 dollars). Original fitted estimates for pooled customer characteristics, not observed losses in a real blackout. Row and column alignment visually checked. ^f2
- The same table's "Cost per Unserved kWh" column declines from $5.03 to $3.07 to $2.18 for residential customers and $100 to $52 to $31 for non-residential customers at those durations (p.xiv). As of February 2026; original modeled unit costs, not marginal-hour costs. ^f3
- The document says its models updated ICE "in early 2026" (p.xiv). Appendix I identifies version 2.2 with Phase 1 plus Phase 2 and version 2.0 with Phase 1. This is not a release dated 2023. ^f4

## Views

- Larsen and colleagues say surveys behind ICE cannot estimate widespread interruptions longer than 24 hours; regional models are needed to capture effects on customers who retain power (pp.56–57). This is an explicit applicability limit, without a numerical confidence level. ^v1

## Summary

ICE converts customer surveys into damage functions for localized interruptions. Residential valuation uses willingness to pay for hypothetical backup service, capturing inconvenience as well as tangible loss. Non-residential valuation elicits costs and savings, with linked models for the probability of a nonzero cost and its magnitude. Statistical sampling, response validation, model selection and cross-validation support the updated functions.

The monetary questions cover momentary, two-hour, eight-hour and 24-hour scenarios. A separate three-day, 20-mile-radius question records coping strategies; it does not elicit the information needed to price those outages. Thus having a long-outage question in the survey does not make ICE a multiday valuation tool. Costs per event increase across the modeled durations while average costs per unserved unit decrease. Neither series establishes the cost of an additional day after the first day.

The report records 4,156 validated residential and 5,287 validated non-residential responses (p.xii) across 15 survey activities and 30 distribution territories (p.ix). Sponsoring utilities are geographically broader than the old database, but additional regions and Phase 3 remained under development. Its caveats discuss business diversion to competitors and spillovers beyond the customers surveyed; adding all customer losses can miss these offsets and indirect effects.

## Key numbers

- 2/8/24-hour event and unit costs: Facts f2–f3, Table ES-3, p.xiv, 2025 dollars.
- 4,156 residential and 5,287 non-residential validated responses: Table ES-1, p.xii; these are responses, not utilities or outage events.

## Methods and limits

- Stated preferences and hypothetical direct costs; statistical precision does not eliminate hypothetical or nonresponse bias.
- Local, short-duration functions. Do not extend the final-hour slope, multiply a one-hour VOLL by weeks, or treat private WTP as deaths avoided.
- The report cites a **2023 Progress Report for ICE Calculator 2.0** (p.59), formerly at https://icecalculator.com/recent-updates. That progress report itself was not retrieved. The subsequent report and repository comparison identify the Phase 1 tool with 2025 and Phase 2 with 2026; 2023 must not be silently used as the release date for this edition.

## Other editions and related material

- Phase 1 report (June 2025): https://escholarship.org/content/qt2x78m2q9/qt2x78m2q9.pdf . Read its indexed conclusion only: it describes updates in late 2024 and early 2025. No separate note created.
- Same Phase 1–2 report and version-comparison memorandum: https://escholarship.org/uc/item/3s61v105 . Repository metadata says version 2.0 was released April 2025 and 2.2 February 2026.
- Original predecessor: [[ICE reliability valuation meta-analysis - Sullivan 2015]].
