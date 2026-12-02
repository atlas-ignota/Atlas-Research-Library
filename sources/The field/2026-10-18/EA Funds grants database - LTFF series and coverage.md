---
type: "source"
kind: "dataset"
title: "EA Funds Grants Database"
author: ["Effective Altruism Funds"]
publisher: "Effective Altruism Funds"
link: "https://funds.effectivealtruism.org/grants"
tier: 2
accessed: "2026-10-18"
areas: ["The field"]
topics: ["AI safety funding series and accounting"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# EA Funds Grants Database

**Provenance.** Read the official database page and its [CSV API](https://funds.effectivealtruism.org/api/grants), and the accounting introductions to official LTFF reports for May 2021, April 2023 and May 2023–March 2024. These reports document what the public rows omit; the database/API is the source recorded here. No complete paid-only AI-safety series reconstructed.

**Who is behind it.** EA Funds publishes its own recommendations and payout narratives. LTFF supported AI risk, pandemics and other longtermist work. Some recipients request anonymization or no public report, so disclosed rows are not the entire portfolio.

## Facts

- The database says "This database lists grants we have recommended in the past" (Grants database). Its CSV fields are "id,fund,description,grantee,amount,round,year,highlighted". There is no paid-date, refund or AI-category field. Original public dataset, accessed 2026-10-18. ^f1
- The [May 2023–March 2024 report](https://funds.effectivealtruism.org/payouts/may-2023-to-march-2024-long-term-future-fund-grant-recommendations) covers "May 1 2023 to March 31 2024 (11 months)". It states "Total funding recommended: $6,290,550" and "Total funding paid out: $5,363,105" and 141 grants paid (Introduction). These are distinct financial statuses in a non-calendar reporting window, not interchangeable 2023 or 2024 totals. ^f2
- The same report says 25 grantees totaling $790,251 were anonymized, and 13 totaling "$529, 819" had no public report (Introduction; odd spacing is original). These explain disclosure coverage, not additional amounts to add to the report's total. ^f3
- The [April 2023 report](https://funds.effectivealtruism.org/payouts/april-2023-long-term-future-fund-grant-recommendations) covers January 1, 2022–April 30, 2023. Its body says "Total funding recommended: $13.0M" and "Total funding paid out: $12.16M", while the page header displays "Total grants: USD 12,600,000". This internal discrepancy is retained rather than silently corrected; another existing source note records its MATS discussion. ^f4
- The [May 2021 report](https://funds.effectivealtruism.org/payouts/may-2021-long-term-future-fund-grants) says "$1.4 million spent in all of 2020" (Introduction), a useful whole-year cross-check. Public API grouping is not assured to reproduce that paid figure. Original fund report; no grant-level reconciliation here. ^f5

## Views

- No judgment about the effectiveness of LTFF's grants is inferred from these amounts. The fund's reporting distinguishes recommendations, payouts, privacy omissions and reporting windows; that distinction is the accounting evidence used here. ^v1

## Summary

The official API is useful for transparent year/fund filters and grant-description classification. It is a recommendations database, not a payment ledger. LTFF totals are broader than AI safety, and descriptions do not provide an authoritative technical/governance tag. Keyword filtering requires an explicit method and dollar-weighted validation.

Payout narratives show why annual public-row sums can disagree with other sources. Reporting windows cross calendar years; recommendation and paid totals differ; some grants are not publicly described. The May 2023–March 2024 report supplies both statuses for the same eleven-month period, while the prior report contains a header/body amount inconsistency. These are reasons to preserve the original labels rather than substitute whichever number is easiest to download. The old donation-statistics page was under construction at retrieval and could not reproduce McAleese's earlier chart sources.

## Key numbers

May 2023–March 2024: $6,290,550 recommended, $5,363,105 paid, 141 paid grants (^f2); not an AI-only or calendar-year total. Earlier reports' differently bounded figures remain separate (^f4–f5).

## Methods and limits

Inspect round and year fields together; avoid repeated payout-window totals; distinguish recommended from paid; reconcile privacy omissions and refunds; classify AI work separately. This note reads accounting introductions, not every grant narrative. No raw API annual sum is presented as authoritative fund spending.
