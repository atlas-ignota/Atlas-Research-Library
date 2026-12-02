---
type: source
kind: post
title: "Autonomously navigating the real world: lessons from the PG&E outage"
author: ["Waymo"]
issued: 2025-12-23
publisher: "Waymo (Waypoint blog)"
link: "https://waymo.com/blog/2025/12/autonomously-navigating-the-real-world/"
accessed: 2026-10-12
license: "© 2019-2026 Waymo LLC (site footer)"
tier: 3
areas: ["Robotics and autonomous weapons", "Cyber and infrastructure resilience"]
topics: ["Remote assistance for driverless vehicles", "Robot behaviour under latency and loss of link"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Autonomously navigating the real world: lessons from the PG&E outage

**Provenance.** A post on Waymo's company blog (Waypoint), bylined "The Waymo Team" and dated 23 December 2025. It gives Waymo's account of its robotaxi service during the PG&E power outage in San Francisco on "This past Saturday" (20 December 2025). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole post with `fetch-source` and checked the draft's four quoted phrases plus every quote below; all held. Lowered from tier 2 to 3: a short first-party blog post.

**Who is behind it.** Waymo, the operator, describing its own fleet's behaviour three days after a widely reported disruption. It has a reputational interest and a regulatory one (its California permits; see [[SFMTA Reply Comments on Prehearing Conference Questions - CPUC R.25-08-013]]). The post gives no count of confirmation requests, stalled vehicles, delay times or the time service was paused. It uses promotional language ("the world’s most trusted driver", "undaunted").

## Facts

- **The outage.** Waymo says "a widespread PG&E outage cut power to nearly one-third of San Francisco" and that the city's Department of Emergency Management advised residents to stay home (opening paragraphs). Waymo is repeating public information here; it does not cite PG&E or the city. ^f1
- **The failure mechanism, in Waymo's words.** "While the Waymo Driver is designed to handle dark traffic signals as four-way stops, it may occasionally request a confirmation check to ensure it makes the safest choice. While we successfully traversed more than 7,000 dark signals on Saturday, the outage created a concentrated spike in these requests. This created a backlog that, in some cases, led to response delays contributing to congestion on already-overwhelmed streets" (third paragraph). The post gives no total of dark-signal encounters, requests or delays, so the 7,000 figure is not a success rate. Original (first-party). ^f2
- **The protocol was set for a smaller fleet.** Waymo says it set up the confirmation protocols "out of an abundance of caution during our early deployment" and is "now refining them to match our current scale". It adds: "While this strategy was effective during smaller outages" (fourth paragraph). ^f3
- **Recovery.** "we temporarily paused our service in the area. We directed our fleet to pull over and park appropriately so we could return vehicles to our depots in waves" (fifth paragraph). The post gives no time for the pause. San Francisco's CPUC filing puts Waymo's reported suspension at 5:55 p.m. and says the largest volume of AV incident reports came after it (6–8 p.m.). ^f4
- **Announced changes** (The path forward): "fleet-wide updates that give our vehicles even more context about regional outages", improved emergency response protocols with continued coordination with Mayor Lurie's team, and more first-responder training. Waymo says "we’ve trained more than 25,000 first responders" in the U.S. and abroad. These are commitments as of 23 December 2025; the post does not evaluate their effect. ^f5

## Views

- **Waymo: the outage, not the fleet, was the main cause.** "The scale of the outage and the sheer number of disabled traffic lights were the primary contributors to city-wide gridlock" (second paragraph). Waymo concedes that its request backlog contributed to congestion "in some cases". The post gives no data to apportion causes. ^v1
- **Waymo: a caution protocol that did not scale.** Waymo frames the problem as a confirmation protocol from early deployment that now needs updating "to match our current scale", with vehicles given outage context so they can "navigate more decisively" (fourth paragraph). ^v2
