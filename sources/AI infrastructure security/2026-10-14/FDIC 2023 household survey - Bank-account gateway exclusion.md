---
type: source
kind: report
title: "2023 FDIC National Survey of Unbanked and Underbanked Households"
author: ["Christensen, Garret", "Presler, Jonathan", "Weinstein, Jeffrey", "Federal Deposit Insurance Corporation"]
issued: 2024
publisher: "Federal Deposit Insurance Corporation"
link: "https://www.fdic.gov/household-survey/2023-fdic-national-survey-unbanked-and-underbanked-households-report"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2023 FDIC National Survey of Unbanked and Underbanked Households

**Provenance.** Official report downloaded by the reading agent with the prescribed helper. The executive summary and account-ownership/reason sections were read; this writer checked the sample description, disability comparison and Figure 1.8 text. November 2024 is printed on the report; no day is needed for the selected evidence. The rolling report webpage returned HTTP 403 in this writer's web call. This note is a selected reading, not a review of all chapters.

**Who is behind it.** FDIC economists/analysts prepared the main report, with the US Census Bureau conducting the Current Population Survey supplement. FDIC's mission includes economic inclusion; recommendations favor access to affordable formal banking. Household-reported observations are primary evidence, not a gateway exclusion experiment.

## Facts

- In June 2023, "4.2 percent" of US households, approximately 5.6 million, had no member with a bank/credit-union checking or savings account (Executive summary, p.1; chapter 1, p.21). As of June 2023; original nationally representative household estimates from almost 30,000 responses. ^f1
- Of unbanked households, 66.2% were "cash only", equivalent to 2.8% of all households (p.7). This includes other paper instruments and means no specified nonbank digital/prepaid use, not necessarily literal use of cash for every payment. Same date; original survey classification. ^f2
- The reason "Don’t have personal identification required to open an account" was cited by 13.0% of unbanked households and named the main reason by 5.1% (Figure 1.8, p.28; accompanying p.29 text). Same date; original self-reports. Respondents could select multiple cited reasons. ^f3
- Among "working-age households with a disability", 11.2% were unbanked, versus 3.7% without disability (p.2; p.22). Same date; original association using the householder's age/disability, not proof that disability caused exclusion. ^f4
- Inability to meet "minimum balance requirements" was cited by 42.3% of unbanked households and was the main reason for 23.3% (p.28). Same date; original reported barrier, not necessarily an identity failure. ^f5

## Views

- FDIC advocates safe, affordable banking and community/provider measures supporting economic inclusion (Executive summary and implications). These policy goals do not require treating a bank account as a prerequisite for every legitimate online action. ^v1

## Summary

The survey identifies a population that a bank-account-only gateway could fail to serve even in a country with high formal account ownership. Choosing an existing financial credential as the only way to bind an agent to an operator would import financial access barriers into the agent system.

The data do not imply that every unbanked household would lose access to every payment gateway. Some use prepaid or other nonbank instruments; a system can accept those or provide an institutional sponsor or independent identity route. Conversely, an account held by one household member does not establish that every other member can transact or delegate through it. Household account prevalence should therefore not be converted into an individual-user success rate.

Document barriers form only one part of the reported reasons for remaining unbanked. Financial constraints, trust and privacy preferences also matter, so a mandatory bank route could burden legitimate users who are capable of providing identification but cannot afford or do not want the associated account. The disability comparison signals a subgroup worth including in a trial; it is not a causal estimate.

The relevant metric is additional exclusion caused by the chosen gateway relative to existing lawful access, rather than simply the percentage of households without accounts. These are this lane's implications, not results or proposals tested in the survey.

## Key numbers

- Unbanked households: 4.2%, about 5.6 million (^f1).
- Cash-only unbanked: 66.2% of unbanked, 2.8% of all (^f2).
- Missing required ID: cited 13.0%, main reason 5.1%, among unbanked (^f3).
- Disability comparison: 11.2% versus 3.7% (^f4).
- Minimum balance: cited 42.3%, main reason 23.3%, among unbanked (^f5).

## Methods and limits

June 2023 nationally representative CPS household supplement conducted with Census. Household status is defined by any member's account, while demographic attributes commonly describe the householder. Self-report, multiple-response reasons and observational subgroup comparisons do not establish causal policy exclusion. Percentages use different denominators and cannot be added. US households are not the population of consequential compute buyers or agent operators. No present-day operator-gateway effectiveness or exclusion trial is supplied.
