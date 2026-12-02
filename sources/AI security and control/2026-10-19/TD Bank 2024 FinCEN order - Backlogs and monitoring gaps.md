---
type: "source"
kind: "report"
title: "In the Matter of TD Bank, N.A. and TD Bank USA, N.A.: Consent Order Imposing Civil Money Penalty"
author: ["Financial Crimes Enforcement Network"]
issued: "2024-10-10"
publisher: "United States Department of the Treasury"
link: "https://www.fincen.gov/system/files/enforcement_action/2024-10-10/FinCEN-TD-Bank-Consent-Order-508FINAL.pdf"
report-number: "2024-02"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["AML alert workloads, coverage gaps and outcome definitions"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of TD Bank, N.A. and TD Bank USA, N.A.: Consent Order Imposing Civil Money Penalty

**Provenance.** Original FinCEN consent order found through the TD enforcement search. Read printed pp. 1-37 and monitoring/lookback provisions on pp. 70-73; retained the full 99-page order and appendix. October 10 date is confirmed by FinCEN's enforcement listing in its FY2025 Year in Review; the helper's signature-page extraction does not supply a date.

**Who is behind it.** Treasury's BSA civil-enforcement authority. Critically, TD admits only facts admitted in its October 10 DOJ plea agreements and neither admits nor denies the remainder (p. 1). FinCEN's findings must not all be labelled criminal admissions. The general relevant period is at least 2012-May 9, 2024, with narrower intervals stated for individual findings.

## Facts

- In 2018 the AML function had "over 70,000 backlogged detection alerts" and roughly 3,000 aged subpoena responses/further-investigation cases, with "less than 60% of alerts falling within benchmarks for timely detection" (II.E.1.a, p. 12). As found October 10, 2024; original supervisory investigation. These are backlog and timeliness measures, not annual alert production or false-positive rates. ^f1
- FinCEN finds TD "failed to investigate thousands of alerts for almost a year" (II.E.1.a, p. 13). Same finding date, addressing the 2016-2019 queue history; original enforcement finding. An eventual green queue status in 2020 is distinct from evidence of review quality. ^f2
- TD failed to appropriately monitor "over $100 billion of non-Zelle P2P transactions" during the order's relevant period (II.E.2.a(2), p. 26). Same finding date; original finding. The footnote names Apple Cash, Block, Cash App, Facebook Pay, Google Pay/Wallet, PayPal and Venmo; this is an affected-flow measure, not proven laundering. ^f3
- For July 2023-April 2024 a purported HVAC company's undetected suspicious activity included "over $3.5 million" across more than 1,000 P2P transactions plus checks, withdrawals and ACH; the bank later filed after law-enforcement prompting (II.E.2.a(2), pp. 29-30). Same finding date; original case example. The USD3.5 million covers the combined activity, not P2P alone; the notice calls it indicative of human trafficking rather than a conviction finding. ^f4
- After a scenario was paused in 2011 for at least a decade, the system "failed to generate over 150 alerts" concerning Customer Group A (II.E.2.b, p. 35). Same finding date; original retrospective finding, distinct from the backlog of alerts actually generated. ^f5
- A 2020 audit found "half of the transaction monitoring scenarios’ mandatory reviews remained outstanding for three years" (II.E.2.c, p. 37). Same finding date; original internal-audit result reported by FinCEN. The underlying internal report was not independently read. ^f6
- The required SAR lookback covers customer activity "from 2018 until the completion" of the phased new-system implementation (VI.B.8, p. 71), expressly including transactions the new system still did not cover during rollout. The detailed lookback report is due "no later than April 2027" (VI.B.10, p. 72). Original prospective obligations as of October 10, 2024, not completed remediation or public outcome evidence. ^f7

## Views

- FinCEN says tuning should examine both false alarms and missed suspicious activity; early TD tuning emphasized SAR conversion and reducing false positives, while later review remained incomplete (II.E.2.c, pp. 36-37). The order links persistent weaknesses to insufficient resources, governance and failure to escalate, rather than treating alert reduction itself as proof of improvement. ^v1

## Summary

This order complements the narrower criminal statement with an unusually detailed account of the monitoring pipeline. It separates absent transaction codes and scenarios from unreviewed generated alerts, failures in manual referrals, inadequate model tuning and delays after an account-exit decision. The 2018 backlog exceeded 70,000 detection alerts, while thousands waited almost a year for investigation. Those figures describe work already queued; transactions outside scenario coverage generated no corresponding queue entry.

The P2P sections identify both missing coverage and misleading coverage claims. Non-Zelle channels exceeded USD100 billion in inadequately monitored flow over the relevant period. Zelle was assigned to wire scenarios whose thresholds did not fit its lower-value activity. A separate customer example combines P2P, checks and ACH in over USD3.5 million of undetected suspicious activity over July 2023-April 2024. These amounts have different populations and must not be added or equated with proven crime.

The order also documents the conflict between minimizing alert volume and testing for missed risk. Scenarios remained paused for years, and half their mandatory reviews were three years overdue in a 2020 audit. Corrective requirements include independent review of historical activity through completion of the replacement system, including gaps during phased deployment. Those are mandated future checks, not evidence that restoration was effective.

## Key numbers

- 2018 queue: over 70,000 detection alerts; roughly 3,000 aged subpoena responses/further-investigation cases; fewer than 60% within internal detection benchmarks (p. 12).
- Non-Zelle P2P: over USD100 billion during the relevant period; combined HVAC-customer example: over USD3.5 million, July 2023-April 2024 (pp. 26, 29-30).
- Lookback: activity from 2018 through phased rollout completion; report deadline no later than April 2027 (pp. 71-72).

## Methods and limits

Enforcement findings combine internal documents, audits and examples; this note does not independently validate those internal records. Findings outside the plea's admitted facts were neither admitted nor denied. No complete false-positive denominator, all-bank base rate, or final lookback outcome is supplied.

