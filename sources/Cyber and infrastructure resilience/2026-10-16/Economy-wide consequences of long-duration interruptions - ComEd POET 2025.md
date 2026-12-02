---
type: "source"
kind: "paper"
title: "A Method to estimate the economy-wide consequences of widespread, long duration electric power interruptions"
author: ["Wing, Ian Sue", "Larsen, Peter H.", "Carvallo, Juan Pablo", "Sanstad, Alan", "Wei, Dan", "Rose, Adam", "Baik, Sunhee", "Smith, Jeremy", "Ramee, Christopher", "Peterson, Ridge"]
issued: 2025-04-08
publisher: "Nature Communications"
link: "http://dx.doi.org/10.1038/s41467-025-58537-4"
doi: "10.1038/s41467-025-58537-4"
accessed: 2026-10-16
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Economic and health costs of power outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
---

# A Method to estimate the economy-wide consequences of widespread, long duration electric power interruptions

**Provenance.** Original peer-reviewed POET application, read in publisher PDF and Europe PMC XML. Nature's plain PDF route produced a cookie page; adding `?error=cookies_not_supported` retrieved the actual 13-page article. Read survey design, results, Discussion and Methods. Table 4 checked visually on PDF p.8.

**Who is behind it.** Boston University, Berkeley Lab, USC, California Energy Commission and Resource Innovations researchers. ComEd funded the study and facilitated customer access. Authors declare no competing interests, but the sponsoring utility benefits from evidence supporting resilience investment.

## Facts

- Customers considered a "20-mile radius" blackout lasting 24 hours, three days or two weeks (p.2). Original 2022 hypothetical surveys in ComEd's northern Illinois territory, not observed disaster costs. Surveys obtained 829 residential, 200 small/medium business and 61 large commercial/industrial responses (Methods, p.9). ^f1
- Table 4 labels its values "Summary of simulated GDP losses" (p.8, $million). The **ComEd Total** row for electricity curtailment plus ancillary impacts is 2,164 / 4,280 / 17,094 for 1 / 3 / 14 days; with **high backup generation** it is 1,874 / 3,666 / 15,221. Original model outputs over a three-month period; table headings and cells visually verified. ^f2
- The abstract instead reports $1.8 / $3.7 / $15.2 billion and 1.3% / 2.6% / 10.4% for 1 / 3 / 14 days: "three-month GDP" (p.1). These headline values are much closer to the high-backup column than the baseline ancillary-impact column; $1.8bn also differs from rounding 1,874m to one decimal. Do not silently treat the abstract as the baseline. ^f3

## Views

- Sue Wing, Larsen and colleagues argue that non-price coping behavior and market breakdowns materially increase modeled losses beyond normal substitution responses. They explicitly warn that mass relocation may be infeasible, model boundaries can cause double counting, and generalization needs more research (Discussion, pp.7–9). No empirical validation against a realized blackout is claimed. ^v1

## Summary

POET links detailed surveys of coping actions to a regional computable general-equilibrium model. Respondents describe relocation, backup generation, closure or relocation of business activity, lost income, spoilage, and costs and savings. These responses are scaled to the service territory and used as additional shocks alongside electricity curtailment. The economic model covers Illinois, Indiana and Wisconsin, with 15 micro-regions, 38 industries and household income classes (Methods, p.10).

Unlike a constant VOLL calculation, the model includes interactions with customers who retain electricity and offsetting expenditure changes. Its comparison of normal market adjustments with ancillary disruption effects is methodologically important. However, it measures GDP over a three-month accounting horizon; it is neither an insurance loss ledger nor a complete monetization of welfare or deaths.

Table 4 gives baseline GDP losses of roughly $2.16bn, $4.28bn and $17.09bn across the three durations. Dividing these by duration gives about $2.16bn, $1.43bn and $1.22bn per outage-day, respectively. These are arithmetic averages of discrete modeled scenarios, not marginal daily costs or an empirically estimated universal curve. The abstract and baseline table disagree, so both are recorded separately above. The table also quantifies a doubled-backup sensitivity.

## Key numbers

- Survey responses: 829 / 200 / 61 by customer segment, p.9.
- GDP scenario rows and accounting horizon: Facts f2–f3, Table 4, p.8 and Methods p.10.
- Average losses per outage-day above are this note's arithmetic from Table 4, without inflation or geographic scaling.

## Methods and limits

- Hypothetical responses, small large-business sample and uncertain feasibility of evacuation. Simultaneous regional outage scenarios can invalidate assumptions about destinations retaining power.
- Static comparative analysis; no endogenous restoration/recovery trajectory. Local industry mix and coping options affect transferability.
- Excludes utility infrastructure capital/O&M losses, adverse health impacts, mortality and security losses (p.9). GDP, output, customer costs and compensating/equivalent variation are distinct and must not be added together.
- Price year is not clearly specified in the inspected article passages; preserve reported dollars rather than label them 2025 purchasing power.

## Other versions

The associated earlier report is *Power Outage Economics Tool: A Prototype for the Commonwealth Edison Service Territory* (May 2024), https://eta-publications.lbl.gov/sites/default/files/poet_final_report_6may2024.pdf ; executive summary inspected, not separately annotated as independent evidence.
