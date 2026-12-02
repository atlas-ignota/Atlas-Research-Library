---
type: source
kind: report
title: "Overview of the Winlink “Hybrid” Network"
author: []
publisher: "Phil Sherrod / Winlink technical documentation"
link: "https://philsherrod.com/Winlink/Winlink_Operational_Modes.pdf"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency communications during prolonged outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Overview of the Winlink “Hybrid” Network

**Provenance.** Read the complete seven-page technical guide, found through Winlink Hybrid searches. No byline or issue date appears in the extracted PDF, so author and issued are unset. Winlink's [companion introduction](https://winlink.org/HybridNetwork) identifies Phil Sherrod as the hybrid network's designer. Full text wanted.

**Who is behind it.** Implementation documentation on the designer's website. Primary for software behavior, with promotional reliability language and an unsubstantiated historical uptime claim; no independent outage evaluation. Software-specific instructions need checking against the installed release.

## Facts
- Conventional service has an "Internet connection between the RMS and a CMS" (p.2); radio-forwarding instead can route through relay gateways to a recipient's pickup station. Undated guide, read 2026-10-13; original architecture documentation. ^f1
- Pickup-station designation must precede radio-forwarding availability by "at least 24 hours" (p.3). Undated documentation; original stated configuration requirement, not independently tested here. ^f2
- Radio-only delivery can take "minutes or hours" (p.4), and cannot deliver to ordinary internet email accounts without an internet bridge. Undated guide; original behavior description. ^f3
- Peer-to-peer uses no RMS/CMS or internet, but needs both stations online together, matching protocol and coordinated frequency: "Both stations must be on the air" (p.4). Undated guide; original operating requirements. ^f4

## Views
- The guide recommends two pickup stations, reserving three chiefly for emergency-management agencies to limit forwarding overhead (p.3); engineering advice, without measured disaster-delivery confidence. ^v1

## Summary
This documentation makes the word Winlink insufficient to specify an outage fallback. Conventional, radio-forwarding and peer-to-peer modes have different infrastructure and coordination requirements. The software also separates message composition from session selection: mismatched types remain queued (pp.5–7).

Library inference: a blackout drill must inspect the entire delivered path. A message accepted by a nearby gateway could still wait for restored internet. Record whether it arrived through the central-server network, through a designated radio-only pickup station or through a direct exchange. Exercise receipt and acknowledgment rather than treating an outbox change as delivery.

A radio-only configuration trades centralized convenience for maintained relays, suitable propagation, receiving schedules and prepared addressing. It can remove a common internet dependency, but it does not create an unlimited messaging service. Plan which messages need to traverse this layer, keep them compact and decide what happens when a pickup station cannot be reached.

For cold-start custodians, preparation should cover both routine radio-only forwarding and a direct fallback between named partners. Validate their setup before the disruption, then repeat the test with networking disabled. Maintain an offline operating reference and spare power for the radio, modem and computer. These are proposed exercise requirements, not capabilities demonstrated by this guide.

## Key numbers
- Pickup setup lead time: at least 24 hours (p.3, ^f2).
- Suggested pickup stations: two, sometimes three (p.3, ^v1).
- Radio-only latency: minutes/hours, not a measured distribution (p.4, ^f3).

## Methods and limits
Design description, no prolonged-outage trial or modern configuration audit. Do not transfer its central-server uptime assertion to radio-only endurance.
