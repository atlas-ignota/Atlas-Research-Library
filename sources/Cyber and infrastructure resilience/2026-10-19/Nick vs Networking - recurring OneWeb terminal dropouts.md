---
type: "source"
accessed: "2026-10-19"
areas: ["Cyber and infrastructure resilience"]
topics: ["Satellite network outages and fallback dependencies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "It’s not Rocket Science – Tracking performance of OneWeb terminals"
author: ["Nick"]
issued: "2025-04-11"
publisher: "Nick vs Networking"
link: "https://nickvsnetworking.com/its-not-rocket-science-tracking-performance-of-oneweb-terminals/"
tier: 3
---

# It’s not Rocket Science – Tracking performance of OneWeb terminals

**Provenance.** Read a network engineer's first-person deployment and troubleshooting account, including correction and comments; found searching OneWeb failure mechanisms.

**Who is behind it.** Practitioner supporting an unnamed remote cellular network. Customer and location are undisclosed; no independent Eutelsat response or raw test series was obtained.

## Facts

- The author reports multiple OneWeb dropouts every few hours, lasting "between 30 seconds and ~3 minutes at a time" (opening reliability account). As of April 11, 2025; original participant report of Hughes HL1120W terminals deployed in 2024. ^f1
- Grafana terminal telemetry and HTTP/ICMP tests correlated loss on two terminals with repeated satellite passes; the author says Eutelsat acknowledged "two faulty satellites in the orbit we are using" (diagnosis paragraph/caption). Same date; original measurements described, company acknowledgement reported second-hand. ^f2

## Views

- Nick remains optimistic about competing LEO providers. His suggested link between ephemeris dates and the New Year outage is speculative; the update/comments explain GPS versus Unix epochs. ^v1
