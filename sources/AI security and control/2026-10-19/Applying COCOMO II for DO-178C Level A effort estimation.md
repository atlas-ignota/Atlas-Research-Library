---
type: source
kind: paper
title: "Applying COCOMO II for a DO-178C Safety-Critical Software Effort Estimation"
author: ["Santos, Lucas Pereira dos", "Ferreira, Maurício"]
issued: 2019
publisher: "Journal of Aerospace Technology and Management"
link: "http://dx.doi.org/10.5028/jatm.v11.1031"
doi: "10.5028/jatm.v11.1031"
accessed: 2026-10-19
license: "https://creativecommons.org/licenses/by/4.0/deed.en"
tier: 1
areas: ["AI security and control"]
topics: ["Cost and effort of high-assurance software development"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Applying COCOMO II for a DO-178C Safety-Critical Software Effort Estimation

**Provenance.** Primary case study found by searching DO-178C development-cost literature. Read the [publisher HTML](https://www.scielo.br/j/jatm/a/JP3r769hwzBy8qKHR9BzCwh/?format=html&lang=en) and [16-page PDF](https://www.scielo.br/j/jatm/a/JP3r769hwzBy8qKHR9BzCwh/?format=pdf&lang=en); visually checked Table 9 on printed p.14/16. Bibliography and open licence verified with `bib`. Full text: Applying COCOMO II for DO-178C Level A effort estimation - Full text.

**Who is behind it.** Both authors are affiliated with Brazil's Instituto Nacional de Pesquisas Espaciais, systems engineering/management. They report a completed commercial project using disguised company/programme names, with no funders declared (p.15). The underlying staffing records and identity are not published for independent audit.

## Facts

- The case is a Level A fly-by-wire software project completed June 2013–December 2017. Company names are disguised; scope includes application/control laws and a US supplier's low-level platform software: "considering the complete software application developed by both companies" (Case study / Project scope, p.6). Original project account, reported 2019. ^f1
- Actual development demand was "270.560 hours of development" (Actual required effort, p.12; period is a thousands separator): 270,560 person-hours, converted using 152 hours/person-month into 1,780 person-months. Staffing is reconstructed month by month; maintenance is excluded. Original project-derived total, 2013–2017. ^f2
- Elapsed time was "4.5 years (54 months)" from conception to certification (p.12). Approximately "170KLOC" was developed and the authors say all DO-178C objectives were reached (p.13). Table 9 confirms actual 170 KLOC, 1,780 person-months, 54 months, versus estimated 140 KLOC, 1,257 person-months and 30.6 months (p.14, columns visually checked). Original actuals versus COCOMO estimates, reported 2019. ^f3
- The paper displays "MRE = | 1780 – 1257|/1780= 0.40" (Discussion, p.13). **Arithmetic discrepancy:** those operands give about 0.294, not 0.40; relative excess over the estimate is about 0.416. The source's repeated 40% claim should not be carried forward as the result of its printed formula. ^f4
- **Derived effort per LOC, not reported money:** 270,560 person-hours / approximately 170,000 reported LOC ≈1.59 person-hours/LOC, or 0.01047 person-months/LOC. The estimate comparison implies 23.4 additional calendar months (76.5% above 30.6) and 523 additional person-months (41.6% above 1,257), with actual code size 21.4% larger. These are Library calculations from ^f2–f3, not a standard-specific marginal certification charge. ^f5

## Views

- Santos and Ferreira hypothesize that uncalibrated COCOMO II insufficiently captures Level A reviews, coverage and independent verification work; they recommend adapting it for DO-178C (Discussion, p.14). This is an explanatory hypothesis from one case, without causal decomposition of schedule or labour. ^v1

## Summary

This is unusually useful public evidence because it supplies both the project denominator and the labour/calendar outcomes. The anonymized programme combines a Brazilian company's fly-by-wire application with a US supplier's platform software. The authors map DO-178C activities onto a COCOMO development model, justify scale factors and effort multipliers, and compare the resulting model estimate with staffing over the completed development lifecycle.

The actual total is 1,780 person-months or 270,560 hours for roughly 170 KLOC over 54 months. That supports an explicitly derived labour-per-line quantity, without assuming a salary or converting into dollars. It is the combined development effort through certification, rather than an evaluator fee or the incremental cost of Level A over ordinary development. The comparison estimate was for a smaller 140 KLOC system and predicted 1,257 person-months and 30.6 months. Calendar duration therefore exceeded this model baseline substantially; it is not an independently documented contractual deadline overrun.

The paper argues that Level A's many independent reviews and verification objectives explain underprediction, but other recorded factors include a developing team, international supplier coordination and scope growth. Its own error arithmetic is inconsistent. The introductory programme description also reports a peak of 48 engineers (p.6), while Table 9 and the verification discussion report a peak of 55 (pp.12,14), without reconciling scopes. The note preserves these limitations rather than treating this one case as an industry price schedule.

## Key numbers

- Actual: 270,560 person-hours =1,780 person-months; about 170 KLOC; 54 calendar months (pp.12–14, ^f2–f3).
- Model: 1,257 person-months; 140 KLOC; 30.6 months (Table 9, p.14, ^f3).
- Derived: approximately 1.59 person-hours/LOC; schedule 76.5% above model baseline (^f5).

## Methods and limits

Single retrospective anonymized commercial case, completed in 2017; no raw timesheets, cost-category ledger, dollar totals, comparison group or separation of code development from certification overhead. Actual and estimated size differ. The two peak-team figures and MRE arithmetic need clarification. Ordinary PDF extraction duplicates or misorders parts of equations/tables; important numbers were checked against rendered pages.
