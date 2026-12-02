---
type: "source"
kind: "webpage"
title: "Mozilla's Decision on Entrust's Root CA Certificates used for TLS"
author: ["Wilson, Ben"]
issued: "2024-07-31"
publisher: "Mozilla dev-security-policy"
link: "https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/jCvkhBjg9Yw/m/dzO2v1AtAQAJ"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Mozilla's Decision on Entrust's Root CA Certificates used for TLS

**Provenance.** Mozilla's final public decision, found through the incident discussion. Read decision and the earlier [May 7 report request](https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/LhTIUMFGHNw), which sets the standard by which the response was assessed.

**Who is behind it.** Wilson is Mozilla Root Store Manager. The assessment is Mozilla's, following public feedback and Entrust reports. The CA's claims and concessions are distinct; Mozilla is not an independent research observer of its own governance.

## Facts

- Mozilla announced a distrust-after date for TLS certificates "issued after November 30, 2024" (decision summary). Nine Entrust/AffirmTrust roots are listed. Original decision, 2024-07-31; this note verifies the announced cutoff, not final Firefox deployment. ^f1
- Earlier, Mozilla required a consolidated public report: "Submission should be no later than June 7, 2024" (May 7 request, final substantive paragraph). The request sought systemic causes, delay allocation, comparison with 2020 commitments and objectively measurable progress. Original requirement, 2024-05-07. ^f2
- Mozilla recognized Entrust's proposed external-RA role for SSL.com, stating SSL.com would remain responsible for "domain validation, certificate issuance, and revocation" and incidents (decision, RA paragraph). This is responsibility allocation, not exoneration of Entrust. Original, 2024-07-31. ^f3

## Views

- Mozilla found the commitments insufficiently different from those given in 2020 and broken in 2024: "the proposed plan was not sufficient to restore trust" (decision rationale). It demanded candid root causes, a credible plan and objective, externally measurable criteria. Original browser judgment; no numerical confidence. ^v1

## Summary

The decision explicitly assesses whether a public remediation proposal credibly breaks an established pattern. Mozilla had asked for more than an inventory of fixes: a systemic explanation, a chronology that attributes delay, an evaluation against prior promises and a measurable implementation plan. It judged the revised response inadequate and constrained future certificate trust.

At the same time, the decision allowed a differently governed service path through SSL.com. Responsibility for validation, issuance and revocation remained with that root operator even if Entrust performed applicant vetting. This preserves the distinction between loss of default trust in Entrust's roots and a prohibition on Entrust doing all related work. The announced cutoff is later than Chrome's final SCT cutoff and uses a different trigger. Neither date should replace the other in a combined timeline.

## Key numbers

- May 7 request; June 7 submission deadline; July 31 decision; November 30 announced issuance cutoff, 2024.
- 147 calendar days from the March 6, 2024 public cPSuri report to the decision (calculated). This is not the time since Entrust's first-ever incident.

## Methods and limits

Primary requirement and decision, not independently measured remediation efficacy. No exact final Firefox release/installation date verified here; do not label the November cutoff as a verified rollout date.
