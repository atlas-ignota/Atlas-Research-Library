---
type: source
kind: legislation
title: "21 CFR Part 810 — Medical Device Recall Authority"
author: ["U.S. Food and Drug Administration"]
issued: 2025
publisher: "Code of Federal Regulations"
link: "https://www.govinfo.gov/content/pkg/CFR-2025-title21-vol8/pdf/CFR-2025-title21-vol8-part810.pdf"
report-number: "21 CFR Part 810; April 1, 2025 annual edition"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 21 CFR Part 810 — Medical Device Recall Authority

**Provenance.** Complete Part 810 read in the official April 2025 annual-edition PDF, pp.118–125, downloaded with fetch-source. It implements FDCA §518(e), 21 USC 360h(e). This note concerns that particular power, not all FDA recalls or consent-decree remedies.

**Who is behind it.** Binding FDA regulation implementing the Secretary's statutory device-recall authority. No complete current delegation chain to individual FDA signatories was established in this pass. The rule's operational instructions are legal requirements, not evidence that the rarely used mechanism has been drilled successfully.

## Facts

- After an opportunity to consult the agency, FDA can require immediate stop distribution, notification and instructions to professionals/facilities to stop use on finding reasonable probability of serious adverse health consequences or death (§810.10(a), pp.119–20): "Instruct these professionals and device user facilities to cease use of the device." Original regulatory text, 2025 edition. ^f1
- The rule defines reasonable probability as "more likely than not that an event will occur" (§810.2(i), p.119). The order identifies the device/model/lots/serials/UDI and grounds, and may require distribution and user inventories, contacts and progress reports (§810.10(b–d), p.120). Original text; this is not an empirically calibrated probability threshold transferable to AI. ^f2
- Review/hearing follows the stop-distribution order; the ordinary hearing window is no later than ten working days from issuance, subject to stated procedural exceptions (§810.11(e), p.121). FDA can affirm, modify, vacate or amend to mandatory recall. Quote: "no later than 10 working days". Original 2025 procedure; do not silently equate this rule's working days with the statute's wording. ^f3
- Mandatory recall does not require taking devices from individuals, and excludes user-facility removal when it creates greater health risk, "unless the device can be replaced immediately with an equivalent device" (§810.13(c), p.122). Original legal constraint, 2025 edition. ^f4
- "Effectiveness checks by the person named in the order are required" (§810.14(c)(3), p.123). Verified written communications, receipt/action confirmations, follow-up to nonresponders and status reports are specified (§§810.15–16, pp.123–25). FDA may add audit checks; these are not a measured all-unit stop rate. Original text. ^f5
- Termination can rest on reasonable efforts to verify notification/instruction, **or** removal/correction eliminating the serious harm condition (§810.17(b), p.125). Exact anchor: "Has taken all reasonable efforts". FDA responds in writing to a termination request within thirty working days (§810.17(c)). Original 2025 rule; termination is not necessarily verified correction of every unit. ^f6

## Views

- Library inference: this is a useful template for model/version identification, intermediary notification and checked execution, with a distinct decision about harm from stopping essential services. Its authority still acts through named people and institutions rather than remotely disabling every device. ^v1

## Summary

The initial compulsory intervention precedes a recall hearing. It tells the named entity to stop distribution and transmit stop-use instructions through the professional/user-facility chain. A later mandatory recall can set the depth, timetable and strategy. This distinction matters for AI hosted through multiple clouds: prohibiting new distribution alone does not describe the duty imposed on existing operators, and delivery of a command does not establish cessation.

The rule makes the affected population legible through model, production and distribution identifiers and demands follow-up beyond one announcement. But its own limits are substantial. Individual patients are outside physical mandatory recall, removal may worsen health risk, and administrative termination can follow reasonable notification efforts. A design that promises universal eradication would overread this source.

Use is rare: the existing GAO-26-107619 note now records that FDA reported only four exercises of this statutory recall authority since 1990, none since 1992. The Custom Ultrasonics orders used a court consent decree, a different channel.

## Key numbers

- Hearing ordinarily within ten working days; written review/recall amendment uses separately specified fifteen-working-day periods (§§810.11–13).
- FDA strategy review within seven working days (§810.14(b)); termination-request answer within thirty (§810.17(c)).
- Each clock has a different trigger; none is a universal discovery-to-stop bound.

## Methods and limits

Complete regulation read; annual edition rather than an asserted complete October 2026 delegation/legal update. No claim that all class I recalls are mandatory, that every recipient is directly prosecuted under this rule, or that filing a judicial challenge automatically stays action.
