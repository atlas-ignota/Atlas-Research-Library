---
type: source
kind: webpage
title: "Keepalive Service — Spot 5.2.0 documentation"
author: ["Boston Dynamics"]
publisher: "Boston Dynamics"
link: "https://dev.bostondynamics.com/docs/concepts/keepalive_service.html"
accessed: 2026-10-12
license: "© Copyright 2026 Boston Dynamics. All rights reserved."
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Keepalive Service (Spot SDK 5.2.0)

**Provenance.** Boston Dynamics' developer documentation for Spot's Keepalive service, SDK version 5.2.0; the navigation lists it as "KeepAlive (BETA)". It is undated, so `issued` is left out. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole page with `fetch-source` and checked all three quotes; all held. Lowered from tier 2 to 3: vendor documentation.

**Who is behind it.** Boston Dynamics documenting its own product: reliable for designed behaviour, silent on deployed configurations.

## Facts

- Purpose: the service "unifies and expands the comms-loss behaviors of Spot". Clients define Policies whose actions "will automatically occur if a client does not send a CheckInRequest within a configurable amount of time". The page's example records an event at 10 s, begins AutoReturn at 15 s, cuts motor power at 25 s and turns the robot off at 60 s (introduction). ^f1
- Timers: "Each Policy has a separate timer". The available actions are recording events, beginning AutoReturn, coming "to a controlled stop, then power motors off", immediately powering motors and computers off, and marking a lease stale (The Policy timer; Actions). ^f2
- No policy is required: "Clients may add or remove a Policy at any time, and the robot does not need any Policy to operate" (introduction). ^f3
- Changes to older safety services: the E-Stop and lease-staleness services "will still work as usual if the Keepalive service is not used, with a few exceptions", including "It is now valid to have no E-Stop configuration". When Keepalive is used, registering an E-Stop endpoint auto-adds a matching Policy, and "It is safe to remove those auto-generated Policies if you wish" (Backwards compatibility). ^f4

## Views

- **Boston Dynamics: comms-loss behaviour is client-configured.** The design treats loss of check-ins as a trigger for whatever timed actions the client chose, from logging to power-off. The page presents this as flexibility, and does not say what a safe default is. ^v1
