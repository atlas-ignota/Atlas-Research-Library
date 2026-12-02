---
type: "source"
kind: "report"
title: "Amended Chapter 11 Trustee’s Initial Status Report — In re Synapse Financial Technologies, Inc."
author: ["McWilliams, Jelena"]
issued: "2024-06-07"
publisher: "U.S. Bankruptcy Court, Central District of California; copy hosted by Cravath"
link: "https://www.cravath.com/a/web/ggvdeakvQFBKSUUsm7bYc/9bBixj/9890-254-06_07_2024-pacer254-main-document-012731-00001-central-district-of-california.pdf"
report-number: "1:24-bk-10646-MB, Doc 254"
accessed: "2026-10-16"
tier: 1
areas: ["AI security and control"]
topics: ["Third-party service exits and continuity of customer state"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Amended Chapter 11 Trustee’s Initial Status Report — In re Synapse Financial Technologies, Inc.

**Provenance.** Trustee’s filed report, located through Cravath’s [court-document index](https://www.cravath.com/news-insights/us-bankruptcy-court-appoints-jelena-mcwilliams-as-chapter-11-trustee-for-synapse-financial-technologies-inc.html). Read substantive report, PDF pp. 2–20. June 6 original and June 7 amendment are versions of this work.

**Who is behind it.** Court-appointed fiduciary Jelena McWilliams, a Cravath partner. Many operational statements relay banks’ accounts; these are not independent forensic findings or adjudicated liability.

## Facts

- The May 13 hearing established users had “lost access to funds” (PDF p. 3); Evolve blamed lost dashboard access. As of 2024-06-07; trustee repeats hearing and Evolve’s motion, docket 137, not independently read. ^f1
- Banks reported about $180m cash versus $265m remaining trial balances, yielding “approximately $85” million apparent shortfall (PDF pp. 10–11). As of June 6; bank estimates relayed by trustee, not established theft or final loss. ^f2
- Synapse and its nonbankrupt brokerage shared a “single, intertwined ledger database” on MongoDB; the brokerage’s last staff and all debtor staff were terminated May 24 (PDF pp. 7–8: “no employees left”). As of report; trustee’s inquiry and former officers/banks’ accounts. ^f3
- Banks needed “additional information” (PDF pp. 9–10): a complete May 17 trial balance, statements, entity boundaries, negative balances, settlement instructions and reserve-versus-user-fund attribution. They generally treated May 17 as the last completed accessible ledger date. As of report; bank requests relayed by trustee. ^f4
- AWS and MongoDB gave “assurances of continued service” despite unpaid bills (PDF p. 17); the estate had “zero available liquidity” (p. 18). As of report; trustee’s own preservation/funding account. ^f5

## Views

- McWilliams judged independent reconciliation infeasible with available funding and likely to delay repayment; she favored prompt release of reconciled funds while acknowledging unequal/partial outcomes (PDF pp. 19–20). This was a recommendation, not a repayment order. ^v1

## Summary

The failure separated cash custody from the records needed to authorize its release. Transactions could enter and leave through different banks. Restoring software access could not by itself establish whose money each bank held. The estate lacked money to rehire technical experts or fund forensic reconstruction, so recovery depended on bank-led work and vendors’ cooperation.

## Key numbers

- $180m available cash; $265m trial-balance claims; $85m difference (PDF p. 10). These are a June 6 snapshot after some earlier distributions, not the later $219m May bank-held FBO denominator.
- May 24 staff termination; May 17 last accessible completed ledger (PDF pp. 7–9).

## Methods and limits

- Contemporaneous trustee inquiry, not a completed transaction audit. Bank accounts and allocation theories conflict. No unique affected-user count or full recovery date is established here.
- Several-week reconstruction estimates were forecasts (PDF pp. 8, 11), not measured outage endpoints.
