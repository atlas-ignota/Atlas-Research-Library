---
type: "source"
kind: "standard"
title: "Recordkeeping for Custodial Accounts"
author: ["Federal Deposit Insurance Corporation"]
issued: "2024-10-02"
publisher: "Federal Register"
link: "https://www.fdic.gov/system/files/2024-09/fr-npr-on-requirements-for-custodial-deposit-accounts.pdf"
report-number: "89 FR 80135–80154; RIN 3064-AG07"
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

# Recordkeeping for Custodial Accounts

**Provenance.** Official FDIC-hosted Federal Register proposal. Read background pp. 80135–80140 and proposed §§375.3–375.4, pp. 80152–80153. Approved September 17, published October 2. This note describes the 2024 proposal, not an adopted rule.

**Who is behind it.** FDIC board and staff, responding to the Synapse failure and deposit-insurance resolution risk. Authoritative on the proposal; its case narrative repeats court and other public records.

## Facts

- Deposit insurance “is only paid in the event of the failure of an IDI” (p. 80137). It does not generally protect against nonbank bankruptcy. As of October 2024; original agency explanation of its insurance function. ^f1
- FDIC says unreliable third-party records could impede prompt insurance determinations even if a partner bank failed (pp. 80136, 80139: “prompt and accurate”). As of proposal; agency risk assessment grounded in Synapse, not a measured insurance payout delay in that case. ^f2
- Proposed records identify beneficial owner, balance and ownership capacity; reconciliations occur “at the close of business daily” (§375.3(b)(2), p. 80152). As of proposal; original proposed requirement, subject to stated exemptions. ^f3
- Outsourced records must remain under “direct, continuous, and unrestricted access” through interruption/insolvency/bankruptcy, with backup recordkeeping, technical capabilities and contractual assignment of third-party access rights (§375.3(c), p. 80152). As of proposal; original proposed safeguards. ^f4
- At least annual independent third-party-record validation, testing, executive certification and annual reporting are proposed (§375.3(c)(4)(iii), §§375.4(a)–(c), pp. 80152–80153). “implemented and tested” appears in the certification requirement. As of proposal; original text, not evidence those tests happened. ^f5

## Views

- FDIC argues consistent industry requirements would improve resolution and protect customers even without a bank failure (pp. 80136, 80139–80140). This is its policy rationale; no causal estimate of prevented freezes is supplied. ^v1

## Summary

The proposal places ultimate recordkeeping responsibility on the insured bank, including when middleware maintains records. It requires more than nominal database access: the bank would need continuing access to a standard data format, backup records and technical capability, daily reconciliation, clear contractual duties and independent validation. Access rights held by the middleware against other parties would have to be assigned to the bank.

The primary statutory focus is prompt deposit-insurance determination when a bank fails, but Synapse showed customers can lose access while banks remain open. Records must reconcile entitlement and custody before funds can be reliably released. The rule therefore offers an institutional design analogy for model gateways: a downstream firm needs independently usable and tested state access that survives supplier insolvency.

The proposal is not proof that enough money exists to satisfy every balance. It contains exemptions, including certain broker/dealer-established accounts (§375.3(d)(3)); its exact reach should not be assumed to cover every brokerage-linked Synapse arrangement.

## Key numbers

- Daily reconciliation; no less than annual independent validation (p. 80152).
- Annual certification/reporting (p. 80153). None is a universal maximum recovery time.

## Methods and limits

- Legal/design analysis of a proposal. No final rule or operational compliance outcome verified in this run. A title/RIN search surfaced the proposal and comment extension, not an identified final adoption.
- Exemptions and proposed status prevent treating this as a universal current bank duty or an actual Synapse repair.
