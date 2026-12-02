---
type: "source"
kind: "report"
title: "In the Matter of Wedbush Securities Inc., Jeffrey Bell, and Christina Fillhart — Order as to Wedbush Securities Inc."
author: ["U.S. Securities and Exchange Commission"]
issued: "2014-11-20"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/litigation/admin/2014/34-73652.pdf"
report-number: "34-73652; 3-15913"
accessed: "2026-10-13"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI deployments outside operator control", "Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# In the Matter of Wedbush Securities Inc., Jeffrey Bell, and Christina Fillhart — Order as to Wedbush Securities Inc.

**Provenance.** Parallel reader read the settled order and [SEC settlement announcement](https://www.sec.gov/newsroom/press-releases/2014-263); parent reopened the order's cover, admission and summary. Primary enforcement evidence.

**Who is behind it.** SEC enforcement order. Wedbush admitted facts and violations in Annex A; the order's findings are not binding on others. Two officials' resolutions are separate. This is a specific case, not a representative estimate.

## Facts
- Wedbush "only pre-approved and authorized the principals for the account" (§63, p.13), delegating downstream-trader approval inadequately. SEC findings concerning July 2011–at least January 2013, issued November 20, 2014. Original enforcement evidence. ^f1
- SEC's announcement describes "thousands of essentially anonymous overseas traders" (second paragraph), and a "$2.44 million penalty" (first paragraph). Original account of the settlement, same issue date. ^f2

## Views
- SEC treats named customer principals as insufficient where underlying traders remain unknown and broker control is ineffective. Its reasoning connects responsibility to actual access management, not merely an approved firm account. ^v1

## Summary
The case documents a serious gap behind an identified market-access provider. Customer principals were approved, while thousands of underlying traders received access without adequate verification and control. The firm faced a penalty and required control remediation.

**Lane interpretation.** Naming a gateway firm and approving its customer can leave the actor using that customer's access unidentified. An agent's valid account credential could create the same logical attribution gap even without a technically forged signature. The finance case establishes the gap in trading; its application to agents is an analogy, not a measured agent incident.

A proposed KYA regime should therefore specify how it identifies the delegate, the principal and any intermediate platform. It should state who is responsible for approving downstream authority and who can audit that approval. An operator registry without those duties may resolve the first account in a chain while missing the actor exercising it.

The remediation/enforcement mechanism matters as much as onboarding. A real investigation may find noncompliance only after substantial activity; the existence of a rule cannot certify all earlier activity was attributable.

This source supports a concrete research test: follow credentials through the full delegation chain and measure where identification or control stops. It does not estimate how often analogous failures occur in agent payment systems.

## Key numbers
- Thousands of downstream traders; $2.44 million penalty (announcement; Fact 2).
- Relevant conduct July 2011–at least January 2013 (order §1).

## Methods and limits
Settled, admitted facts in a specific case; no universal-compliance claim. Do not describe the entire order as merely unadmitted allegations. Full text wanted.
