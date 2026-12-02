---
type: source
kind: report
title: "2025 Survey and Diary of Consumer Payment Choice: Summary Results"
author: ["Foster, Kevin", "Hitczenko, Marcin"]
issued: 2026
publisher: "Federal Reserve Bank of Atlanta"
link: "https://www.atlantafed.org/-/media/Project/Atlanta/FRBA/Documents/research-and-data/surveys/consumer-payments/survey-diary-consumer-payment-choice/2025/2025-SDCPC-results-report.pdf"
report-number: "2026 No. 26-1"
tier: 1
accessed: 2026-10-14
areas: ["AI infrastructure security"]
topics: ["Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2025 Survey and Diary of Consumer Payment Choice: Summary Results

**Provenance.** Primary Federal Reserve report and its [official workbook](https://www.atlantafed.org/-/media/Project/Atlanta/FRBA/Documents/research-and-data/surveys/consumer-payments/survey-diary-consumer-payment-choice/2025/dcpc2025-tables-for-web.xlsx) were downloaded with the library helper. A reading agent read the report and extracted cached workbook cells; this writer checked the report methods and relevant narrative and independently recalculated the extracted shares. PDF edition says May 2026; the agent found a June 2026 landing-page date. No day or DOI was established, so issued remains 2026. Complete 24-page report plus selected companion tables: 2025 Consumer Payment Choice - Federal Reserve - Full text.

**Who is behind it.** Foster is a survey director and Hitczenko a statistician at the Atlanta Fed. Atlanta/Boston Reserve Banks and Federal Reserve Financial Services collaborate, with USC's survey team. Their stated views are the authors', not necessarily Federal Reserve policy. This is primary survey evidence, without a vendor's agent-protocol marketing interest.

## Facts

- There were "6,079 respondents" in the October 2025 US consumer survey/diary (p.5). As of October 2025; original self-reported payment records, not agent or business transactions. ^f1
- The official workbook's "Payment cards" and "Electronic payments" rows give all-payment shares of 67.023% and 13.102% by count, and 36.204% and 42.633% by value (Table 6, L32/L36 and W32/W36). Electronic here means the report's ACH instruments BANP/OBBP (p.5). Same date; original weighted statistics. Their sums, 80.125% count and 78.838% value, are this lane's conditional gateway-surface arithmetic. ^f2
- The workbook's "Remote" columns give combined cards-plus-ACH shares of 89.286% count/84.065% value for payments, 89.217%/84.306% for purchases and 89.354%/84.004% for bills (Tables 8, 10 and 12, D32+D36 and G32+G36). Same date; original statistics plus this lane's sums. Remote includes more than online checkout; purchases include P2P and asset transfers. ^f3
- Report p.12 says remote purchases use cards for "76 percent by number" and "67 percent by value", whereas workbook Table 10 gives 77.397% and 57.007%; the prose resembles all-purchase Table 9b instead. As read 2026-10-14; original internal inconsistency. This note uses the workbook and does not infer that either edition was officially corrected. ^f4

## Views

- Foster and Hitczenko interpret the payment mix as continued movement away from paper and distinguish low-value cash/card use from higher-value electronic payments (pp.10,23). They make no claim about mandatory agent-operator checks or their effectiveness. ^v1

## Summary

The data provide a useful payment-rail benchmark for a concrete jurisdiction and population. Under a counterfactual in which every card and ACH transaction crossed a participating check, those rails could expose about four-fifths of all US consumer payments and roughly nine-tenths of remote payments by count. The corresponding value shares differ, illustrating why transaction count alone is a poor proxy for consequential spending.

This scenario requires careful interpretation. It is an estimate of the existing rail surface, not observed operator-check coverage. It assumes participation across issuers, acquiring institutions, processors, banks and relevant acceptance routes. It does not demonstrate that an agent's authority or ultimate principal is visible at the check, that every transaction is classified correctly, or that an attacker could not switch instruments. These are this lane's conditions for applying the data.

The remote categories are closer to agent commerce than all retail spending, but still include ordinary humans, bills, transfers and activities whose harm differs sharply from a compute purchase. The survey does not weight transactions by strategic consequence. A banked buyer can also delegate to an agent without the rail learning the delegation; conversely, a merchant can check an accountable principal even when payment uses another rail.

The workbook is particularly important because the report's remote-purchase prose disagrees with its companion table. The full text preserves that disagreement.

A proposed gateway needs a separate end-to-end trial: measure what share of targeted actions uses covered rails, how attribution survives intermediaries, where requests bypass the check, and which legitimate customers recover from failed verification. This survey supplies a baseline for planning that trial, not its result.

## Key numbers

All are percentages of October 2025 US consumer payments; count and value are distinct. Sums are this lane's calculations, rounded to three decimals, not precision/uncertainty claims.

| Denominator | Cards count/value | ACH count/value | Combined count/value | Location |
|---|---:|---:|---:|---|
| All payments | 67.023 / 36.204 | 13.102 / 42.633 | 80.125 / 78.838 | Table 6, L32/L36, W32/W36; ^f2 |
| Remote payments | 56.373 / 25.623 | 32.913 / 58.443 | 89.286 / 84.065 | Table 8, D32/D36, G32/G36; ^f3 |
| Remote purchases | 77.397 / 57.007 | 11.820 / 27.300 | 89.217 / 84.306 | Table 10, same cells; ^f3 |
| Remote bills | 34.812 / 17.774 | 54.542 / 66.230 | 89.354 / 84.004 | Table 12, same cells; ^f3 |

## Methods and limits

Annual consumer survey plus three-day transaction diary, weighted US estimates. Public data include individual, day and transaction files (pp.5–6). Businesses and agent actions are not measured. Card totals include prepaid, gift and EBT cards; excluding that row reduces the Table 6 combined surface to 78.212% count/78.365% value, this lane's subtraction. Missing location/classification means category subtotals need not exactly equal overall totals (table footnotes). No gateway adoption, principal-binding, evasion or exclusion rates are supplied. The report also gives inconsistent mobile-payment shares across its abstract, p.16 and conclusion; no mobile-share estimate is used here. Confidence-interval tables exist but were not extracted or propagated for the combined scenario.
