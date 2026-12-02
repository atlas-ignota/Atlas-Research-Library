---
type: source
kind: report
title: "Critical Infrastructure Protection: Actions Needed to Address Significant Cybersecurity Risks Facing the Electric Grid"
author: ["U.S. Government Accountability Office"]
issued: 2019-08-26
publisher: "U.S. Government Accountability Office"
link: "https://www.gao.gov/products/gao-19-332"
report-number: "GAO-19-332"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid reliability mandates and implementation timing"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GAO-19-332 — Grid cybersecurity thresholds and coordinated attacks

**Provenance.** Official report PDF plus its live GAO recommendation tracker, found through searches on coordinated attacks and generation coverage. Read classification discussion pp.14–15, coordinated-attack analysis pp.50–52, conclusions/recommendations and capacity methods pp.61–62; skimmed consequence-study comparisons pp.29–31. Not a complete fresh review of its wider national-strategy findings.

**Who is behind it.** Independent congressional audit agency. The report compares standards, interviews FERC/NERC and uses EIA generation data. Its capacity estimate is a screening calculation, not an inspection of every site's actual controller or cyber architecture.

## Facts

- At December 2017, “at most about 20 percent” of U.S. generation capacity was at plants with medium-impact systems (p.15). GAO selected non-nuclear plants using net summer capability as a proxy and a 1,500 MW screen (pp.61–62). Original GAO calculation; this is historical and not a present low-impact capacity census. ^f1
- NERC officials said actual coverage could be below that ceiling because they encouraged controller disaggregation below 1,500 MW (p.15 n.35). FERC did not centrally retain plants' exceptional planner-based medium designations beyond individual audits (p.50 n.78). The latter is “does not track or retain information” (p.50). As of the 2018–2019 audit; original interviews and records review. ^f2
- GAO found the threshold analysis “did not evaluate the potential risk” of geographically distributed coordinated attacks (p.50). FERC said it lacked information for a credible scenario (pp.50–51). As of report issuance; original audit finding. ^f3
- The [live tracker](https://www.gao.gov/products/gao-19-332) now marks recommendation 3 “Closed – Implemented” and describes FERC's March 2026 approval of low-impact authentication, credential-protection and malicious-communications controls. Original GAO follow-up status, accessed October 15, 2026; closure is not an independent attack-survivability test. ^f4

## Views

- GAO challenges the assumption that attacking more small systems necessarily costs proportionately more: common vulnerabilities could make additional compromises easier (pp.51–52). It recommends assessing aggregate risk and then deciding whether thresholds need change. No numerical attack probability or loss threshold is supplied. ^v1
- NERC's response defended system diversity and disaggregation while acknowledging that low-impact systems could be more vulnerable and that standards must evolve (pp.51,54–55). GAO does not accept diversity as a substitute for coordinated-risk evaluation. ^v2

## Summary

This is the strongest located public historical capacity calculation, but it should not become the claim that exactly 80% of today's generation is low impact. GAO analyzed 2017 EIA plant data, excluded nuclear plants from its eligible large-plant numerator because NRC governs their cyber plans, used a proxy capacity measure, and could not observe actual controller segmentation. Planner-designated exceptions were not centrally tracked.

The complementary percentage therefore combines classification and jurisdiction issues; it is not a measured low-impact share. The standard itself also has additional medium routes below 1,500 MW. Transmission and control-capacity shares are not computed here.

The enduring finding concerns correlated failures. The threshold was supported partly by single-contingency reserves and expected neighboring support, whereas a geographically distributed attack could remove resources in multiple regions simultaneously. Disaggregating a plant limits one controller's span but does not establish independence from common software or external services.

GAO's subsequent closure records a regulatory response, culminating in CIP-003-11 approval. It does not establish immediate implementation: NERC's catalogue sets enforcement for July 2029, documented in the separate standard note.

## Key numbers

- At most about 20% generation coverage ceiling, December 2017 (p.15): f1.
- EIA-860 plants with generators ≥1 MW; net summer capability proxy; non-nuclear 1,500 MW plant screen (pp.61–62).
- No current MW, transmission-MVA or control-span census.

## Methods and limits

Performance audit January 2018–August 2019; EIA reliability checks, interviews and standards review. Generation screening is neither a controller inventory nor an exploitability model. Underlying sensitive federal attack studies were not independently read.

## 2026-10-16 — codex-2 — gpt-6 (Codex)

**Provenance.** Delegated reader read the original report's incident section, printed p.28 and n.55, plus reporting-change note p.51 n.81. This addition concerns incident reporting; the live 2026 recommendation tracker does not update the old incident history.

### Facts
- GAO reports seventeen DOE events in 2014–2018 initially suspected to be cyber related, later narrowed by DOE to four cybersecurity-related events with no reliability/availability disruption or outage (p.28 n.55). Exact fragments: "17 events" and "only four". GAO repeats DOE's analysis; it is not a new independent forensic count or an annual breakdown. ^f-c2-20261016-1
- GAO's no-outage statement is attributed to DHS, DOE and NERC and concerns reported U.S. incidents known during the audit, which ran January 2018–August 2019 (pp.4,28). It does not establish absence of cyber activity or update outcomes through 2026. ^f-c2-20261016-2
- GAO records approval of CIP-008-6 on June 20, 2019, effective January 1, 2021, broadening reporting to compromises/attempts against ESP/EACMS plus attributes, recipients and deadlines (p.51 n.81). Original audit's regulatory chronology; exact requirements are in the standard. ^f-c2-20261016-3

### Interpretation and limits
**Library inference.** Public DOE rows are provisional reporting records, not all confirmed cyberattacks. The seventeen-to-four reclassification demonstrates why a keyword count and a confirmed-cause count differ. The report does not supply per-year reclassification or incident identifiers, so its aggregate cannot be reconciled row by row here. Do not refresh its no-outage statement using the March 2026 status of an unrelated strategic-planning recommendation. Later sPower visibility/communications evidence must be read separately. ^v-c2-20261016-1
