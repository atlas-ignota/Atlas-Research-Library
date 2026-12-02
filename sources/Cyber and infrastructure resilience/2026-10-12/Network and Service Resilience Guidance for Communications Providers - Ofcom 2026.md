---
type: source
kind: standard
title: "Network and Service Resilience Guidance for Communications Providers"
author: ["Ofcom"]
issued: 2026-06-16
publisher: "Ofcom"
link: "https://www.ofcom.org.uk/siteassets/resources/documents/consultations/category-1-10-weeks/272921-resilience-guidance-and-mobile-ran-power-back-up/associated-documents/network-and-service-resilience-guidance-for-communications-providerspdf?v=419620"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Gas and telecommunications during prolonged blackouts"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Network and Service Resilience Guidance for Communications Providers

**Provenance.** June 2026 edition linked from Ofcom's live resilience page; read power, access and aggregation/backhaul passages. Earlier September 2024 guidance is another edition of this work; no separate note created. Full text: Network and Service Resilience Guidance for Communications Providers - Ofcom 2026 - Full text.

**Who is behind it.** UK regulator's expectations under telecom security duties; guidance, not verified equipment capability.

## Facts

- New active fixed-access cabinet installations are expected to have backup; "approximately four hours" is good practice (§4.2.1, p.26). Original June 2026 guidance; greater duration where longer outages are frequent. ^f1
- Larger aggregation sites may need "permanent electricity generators on site" that can be refueled in operation (§4.2.2, p.28). Original guidance, 2026; no fixed multi-day guarantee. ^f2

## Views

- Ofcom expects mobile power measures proportionate to risk rather than prescribing one universal runtime here (§4.2.1, p.26); risk-management reasoning, without a quantified assurance claim. ^v1

## Summary

The guidance distinguishes customer premises, access equipment and larger aggregation sites. Power requirements depend on the role and consequences of failure.

Library inference: use this architecture distinction when specifying restoration links. Independently power the local terminal and identify every active intermediate component. A working local router cannot compensate for a failed powered access cabinet, and a running mast does not establish a working aggregation path.

Refuelable generation extends operation only if the refill sequence works in the intended event. State the fuel reserve, supported load, delivery frequency, delivery access and fallback. A nominal battery figure should also be tied to temperature, condition and state of charge, then measured under the essential service load.

This guidance is helpful for design questions but is not a substitute for operator evidence. The relevant restoration acceptance test is successful communication between required participants for the chosen outage duration, with shared dependencies deliberately unavailable.

## Key numbers

- About four hours: new active fixed-access cabinets, [[#^f1]]; good practice rather than measured fleet capability.

## Methods and limits

Normative and risk-based; publication/version date verified on official landing page. No empirical utility backup-autonomy inventory.

## 2026-10-18 — codex-2 — gpt-6: automated configuration authority

**Provenance.** Read official June 2026 PDF §§1.1,5.2,5.5,6.1 and the existing companion full text. Original regulator guidance, not operator deployment evidence; topics retained.

### Facts
- Describes ML systems that "make automated network changes" (§5.5,p.48). As of June 16, 2026; original guidance. ^c2-20261018-telecom-f1
- Warns of "catastrophic network failure" from automation and expects implementation diligence (same section). Same date; original warning, not an estimated probability. ^c2-20261018-telecom-f2
- Tests should include the "back out approach" (§5.2.1.3,p.44); representative-load testing and documented pre/post-change criteria appear in §5.2.1.1,p.43. Same date; original expectations. ^c2-20261018-telecom-f3

### Views and limits
Ofcom expects explanation of AI/ML failures and repeat resilience testing after relevant configuration changes. Guidance informs compliance work, while proportionate alternatives remain possible (§1.1,pp.3–4). It does not impose a universal per-event human approval rule or certify a particular autonomous platform. ^c2-20261018-telecom-v1

