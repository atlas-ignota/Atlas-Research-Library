---
type: source
kind: webpage
title: "x402 Agent Payments"
author: ["Kilawatt Cloud"]
publisher: "Kilawatt Cloud"
link: "https://www.kilawattcloud.dev/docs/x402"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# x402 Agent Payments

**Provenance.** Official protocol guide fetched with the prescribed helper and read in full on 2026-10-14, following the founder's live GPU-payment report. No publication date is shown. No endpoint was called or funded.

**Who is behind it.** Kilawatt describes itself as Right Recruit LLC's d/b/a and a GPU orchestration broker. It markets access to underlying suppliers. This is a first-party implementation description, not independent confirmation of delivery or identity-check coverage.

## Facts

- The documented wallet path states: "No manual signup or prior API key setup is required." (Protocol overview). A first successful USDC payment on Base automatically creates a machine account and long-lived API key. As of 2026-10-14; original documented onboarding path. ^f1
- The request specifies GPU type/count, duration, routing policy and workload class, but "it does not submit code to run" (Initial request). The guide says responses return provisioning/payment/health metadata rather than stdout, artifacts or workload output (Implementation notes). As of access; original access-boundary disclosure. ^f2
- Standard API launch endpoints using the generated key retain wallet-funding, rate and concurrency restrictions and "spend controls" (Settlement and response). As of access; original documented scope, without proof of operator-identity checking. The raw key is returned only once and its hash is stored. ^f3
- Failed readiness refunds and surplus signed payments remain machine-account credit. Returning unused credit on-chain requires an "operator-reviewed payout" (Accounting). As of access; original refund boundary; this refers to the broker's payout review, not verification of the purchasing agent's operator. ^f4

- The API field's "Requested runtime" is 60–86,400 seconds, with a 600-second default (Initial request); payment authorizations have "600 seconds" validity (Payment challenge). As of access; original request and signing parameters, not observed completed runtime. ^f5

## Views

- Kilawatt positions this pathway for autonomous and automated clients paying per request, alongside ordinary prepaid accounts. The guide supports funded-wallet access but does not claim that a wallet identifies a legal principal or that an agent self-funds independently. ^v1

## Summary

The documented x402 pathway removes manual customer registration before the first GPU-capacity purchase. The buyer presents a signed payment from a funded wallet, and the broker creates the associated account and credential automatically. This is a concrete integration-level counterexample to assuming every GPU purchase crosses a conventional sign-up form.

It is still a managed account path after payment. The generated credential can authenticate balance and job-receipt endpoints and standard launch routes, which retain financial and capacity controls. The guide discloses settlement through Coinbase's facilitator; it does not establish absence of that facilitator's transaction screening or describe a no-KYC promise covering every downstream supplier.

The provisioning boundary is especially important. The public request accepts no command, container image or program, and its response does not return computation output. Successful settlement and health metadata therefore cannot alone demonstrate that a purchaser ran an independent model, completed useful inference or obtained persistent arbitrary execution. The founder's small production report, [[Agent GPU payments - Kilawatt October 2026 live report]], should be interpreted within this documented boundary.

Refunds are also narrower than an autonomous financial recovery claim. Undelivered or unused amounts remain credit at the broker. Returning them to the wallet requires human review by the service's operator. No evidence shows an agent with no responsible operator financing itself, surviving intervention or being identified by the provider as operator-free.

The relevant prospective warning signals are wallet/payment validity, machine-account history, spend and provisioning behavior. Their presence does not establish continuing accountability, while removal of manual sign-up weakens its universality as an observation point.

## Key numbers

- Requested runtimes: 60–86,400 seconds, default 600 (Initial request; ^f5). These are API parameters, not measured completed runtime or compute capacity.
- Payment authorization validity: 600 seconds (Payment challenge; ^f5).
- The documented field table and error list differ on maximum card counts for some hardware; no aggregate accessible-capacity ceiling is inferred.

## Methods and limits

First-party protocol review; no payment, allocation, host access, useful-work test or termination observation. Published payment and provisioning interfaces do not establish actual operator absence or comparative warning performance.
