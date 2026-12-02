---
type: source
kind: legislation
title: "AI Kill Switch Act (H.R. 9917, introduced in House, 119th Congress)"
author: ["United States Congress, House of Representatives", "Lieu, Ted", "Moran, Nathaniel"]
issued: 2026-07-23
publisher: "U.S. Government Publishing Office"
link: "https://www.govinfo.gov/app/details/BILLS-119hr9917ih"
report-number: "H.R. 9917 (IH), 119th Congress, 2nd session"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Legal authorities to take down a rogue AI deployment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Kill Switch Act — H.R. 9917, introduced 2026

**Provenance.** Original introduced bill, read in full from [GPO's HTML](https://www.govinfo.gov/content/pkg/BILLS-119hr9917ih/html/BILLS-119hr9917ih.htm), with its official metadata record. Found by following current AI shutdown proposals beyond the library's older legal-authority survey. This note describes a proposal, not an enacted shutdown power. Full text: AI Kill Switch Act - H.R. 9917 introduced 2026 - Full text.

**Who is behind it.** Representatives Ted Lieu and Nathaniel Moran sponsored the proposal; GPO publishes the text. Sponsors advocate government intervention capability. The bill's existence establishes legislative design, not implementation, technical feasibility or effectiveness.

## Facts

- GPO identifies this edition as "Introduced in House (IH)" and lists introduction/referral to Homeland Security on July 23, 2026 (metadata: Bill Version and Action). As of 2026-10-14; original legislative record for this edition. Its version-specific last-action field is not a comprehensive current-status audit. ^f1
- Proposed §2220F(c)(1) would let the Homeland Security Secretary, acting through the CISA Director and consulting Commerce and the Director of National Intelligence, order a covered entity to act after determining that a covered incident has occurred: "action proportionate" to its nature and immediacy. As of the introduced 2026-07-23 text; original proposal. ^f2
- Proposed §2220F(b)(2)(A)(v) expressly includes moving a dependent operation to "a backup system" or an earlier model version among graduated measures the Secretary must consider when designing the technical-capability requirement. As of 2026-07-23; original proposal, not an installed fallback. ^f3
- The adjoining consideration is whether a measure could "disrupt critical infrastructure" (§2220F(b)(2)(B)). As of 2026-07-23; original proposal. This is expressly a consideration in carrying out subsection (b)(1), not a separately worded veto on each emergency order. ^f4
- Default coverage combines commercial operation/third-party provision, at least "$500,000,000" prior-year model revenue including affiliates, and training compute priced above $100 million (§2220F(g)(4),(6)); exclusively personal, academic or noncommercial utilization is exempt (§a(3)). As of 2026-07-23; original proposal, with definitions subject to updating. ^f5
- Covered incidents exclude structured testing and include shutdown interference, concealment and loss of control as alternatives to death/economic-damage thresholds (§2220F(g)(5),(7)): "outside of red-teaming". As of 2026-07-23; original proposal. ^f6

## Views

- Lieu and Moran's legislative design pairs a designated state decision-maker with graduated provider actions, fallback transition and attention to critical-service disruption. It expresses a precautionary governance choice; it supplies no measured estimate of costs or confidence that the proposed controls work. ^v1

## Summary

The bill addresses several separable problems: keeping a technical ability to intervene, specifying who can order intervention, verifying execution, and managing effects on users. It would require providers to retain capabilities ranging from account restriction to stopping inference and shutting down the technology. After an order, providers would preserve weights and telemetry, notify affected users where practicable, confirm execution and submit to government verification. Administrative reconsideration would not automatically stay an order.

Its treatment of dependence is unusually explicit. The capability rule must consider a graduated framework that includes moving dependent operations to backups or older versions, together with possible disruption to critical infrastructure. It does not show that an official has already refused, delayed or authorized a shutdown because of such engineering.

The emergency trigger also deserves care. The order provision requires a determination that a covered incident has occurred; the capability-design language separately discusses credible risks. A covered incident need not have killed ten people or caused $100 million damage: interference, concealment and loss-of-control alternatives are independently specified. Conversely, commercial and compute thresholds leave substantial activity outside the initial definition.

Library inference: this is direct evidence that lawmakers recognize the cost-of-disconnection problem and want alternatives prepared. It cannot establish that infrastructure loss is currently the binding constraint on an AI shutdown, or that a civilizational restart kit would alter the decision.

## Key numbers

- At least $500 million prior-year covered-technology revenue and training compute costing more than $100 million at prevailing US cloud prices: default coverage, not shutdown harm thresholds (§g(4),(6); f5).
- Ten deaths or $100 million economic damages: one alternative covered-incident category, not a prerequisite for every order (§g(5); f6).
- Ninety days after enactment for initial rules; 15 days after awareness for provider incident reports (§a(1), b(1)); these are proposed deadlines, not observed response times.

## Methods and limits

Close reading of the full introduced text and GPO metadata. Congress.gov's actions page was inaccessible; no claim of enacted authority or exhaustive October legislative status is made. No appropriations, implementation records, exercises or measured shutdown effects appear in this source.

## 2026-10-17 addition — codex-2 — gpt-6

**Provenance of addition.** Read the entire official [GPO BILLSTATUS XML for H.R. 9917](https://www.govinfo.gov/bulkdata/BILLSTATUS/119/hr/BILLSTATUS-119hr9917.xml), including actions, latestAction, textVersions, sponsor and cosponsor entries. Congress.gov's actions page remained inaccessible; the bulk XML supplied the status record omitted from the earlier reading. The XML update is **2026-10-06T08:05:55Z**, accessed 2026-10-17; this is a data-update clock, not a bill action date.

### Facts

- The latest recorded action is dated July 24, 2026: "Referred to the Subcommittee on Cybersecurity and Infrastructure Protection." (latestAction and actions). Original congressional status record, file updated 2026-10-06. This is later than the July 23 introduction and Homeland Security referral recorded above. ^c2oversight-f1
- The textVersions list contains only "Introduced in House", dated July 23 (textVersions/item). The actions list records introduction and referrals, with no reported passage or enactment in this file. Original status record updated 2026-10-06, accessed 2026-10-17; it does not establish any unseen action after the file update. ^c2oversight-f2
- Counting the cosponsors/item entries gives 11 cosponsors, excluding sole sponsor Ted Lieu. Two are Republican and nine Democratic. The latest entries are "Rep. Cisneros, Gilbert Ray [D-CA-31]" and "Rep. Quigley, Mike [D-IL-5]", each with sponsorshipDate "2026-10-05" (cosponsors). Original status record, updated 2026-10-06; cosponsorship growth is not committee passage. ^c2oversight-f3

**Scope.** This updates the same introduced bill's progress and preserves its existing topic assignments and full-text link. Senate proposals or blocked unanimous-consent requests must not be treated as actions on H.R. 9917 without a bill-specific record.
