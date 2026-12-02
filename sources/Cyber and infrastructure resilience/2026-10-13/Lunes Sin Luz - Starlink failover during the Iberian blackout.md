---
type: source
kind: post
title: "Lunes Sin Luz: Spain and Portugal’s Historic Outage"
author: ["Madory, Doug"]
issued: 2025-05-01
publisher: "Kentik"
link: "https://www.kentik.com/blog/lunes-sin-luz-spain-and-portugals-historic-outage/"
accessed: 2026-10-13
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency communications during prolonged outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Lunes Sin Luz: Spain and Portugal’s Historic Outage

**Provenance.** Read the article including its May 2, 2025 correction; found by tracing actual satellite behavior during grid loss.

**Who is behind it.** Doug Madory, Kentik Director of Internet Analysis, uses primary network telemetry. Vendor blog promotes observability products; evidence is independent of SpaceX but limited by telemetry visibility.

## Facts
- The corrected analysis says Spanish users were diverted from Madrid to London/Milan PoPs "without the loss of service" (Update: May 2, 2025), conditioned on "assuming they could still power their dishes". As of April 28, 2025; original aggregate-traffic analysis, not a census of individual terminals. ^f1
- Confirmation compared traffic to the three PoPs as Madrid fell and London/Milan rose (May 2 update): users "were reassigned IP addresses". As of April 28; original measurement interpretation. ^f2

## Views
- Madory infers some diversions used intersatellite lasers because of distance; not disclosed route telemetry (May 2 update). No quantified confidence. ^v1

## Summary
The initial article entertained an apparent Spanish Starlink outage. Its correction identifies a service-preserving geographical diversion instead. Losing traffic to an IP range or local point of presence is not sufficient to establish that the subscriber lost service.

Library inference: regional-blackout evidence should track the user through failover, rather than keeping geography fixed in the measurement. A changing address can make the old endpoint disappear even when traffic continues elsewhere. Conversely, aggregate traffic at a replacement PoP cannot establish that every particular user remained connected.

This is useful evidence for the relatively favorable scenario in which a distant provider network remains powered and operational. It supplies a real example of working alternate geography, while leaving the scenario of widespread gateway or operator failure unresolved. It is also a brief event, not a test of weeks of endpoint charging or ground-facility resupply.

For TQ-7, keep the corrected result together with the earlier observation. An exercise should log terminal power, user-perceived delivery, addressing changes and the actual surviving destination. Compare acknowledged messages, not just traffic at the failed region's normal exit.

Do not transfer the result to Starshield solely because both products involve SpaceX technology. The proposed configuration, service and administrative arrangement must be identified before deciding whether the relevant route or fallback is shared.

## Key numbers
- April 28, 2025 blackout; May 1 publication, May 2 correction.
- Three compared PoPs: Madrid, London, Milan (Update, ^f2). No individual-terminal continuity rate.

## Methods and limits
Aggregate NetFlow, BGP and IP-location analysis. Intersatellite route attribution is an inference; surviving foreign infrastructure and powered terminals are essential conditions.
