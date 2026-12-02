---
type: source
kind: webpage
title: "AutoReturn Service — Spot 5.2.0 documentation"
author: ["Boston Dynamics"]
publisher: "Boston Dynamics"
link: "https://dev.bostondynamics.com/docs/concepts/autonomy/auto_return"
accessed: 2026-10-12
license: "© Copyright 2026 Boston Dynamics. All rights reserved."
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link", "Humanoid robot functional safety and certification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AutoReturn Service (Spot SDK 5.2.0)

**Provenance.** Boston Dynamics' developer documentation for Spot's AutoReturn service, SDK version 5.2.0. It is undated, so `issued` is left out. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole page with `fetch-source` and checked all three quotes; all held. The illustrative path images were not seen. Lowered from tier 2 to 3: vendor documentation.

**Who is behind it.** Boston Dynamics, the robot's maker, documenting its own product. Vendor documentation is reliable for intended behaviour, but it says nothing about how deployed fleets are configured or how often recovery works.

## Facts

- Default on communication loss: "If you are piloting Spot through an area inaccessible to people and suddenly lose the communication link to Spot, the standard behavior is for Spot to sit down and power off" (Why would I want to use AutoReturn?). ^f1
- AutoReturn instead "will walk Spot back along a recently traversed path. It can be configured to happen automatically when Spot stops receiving commands from a user", and "must be explicitly enabled" (What is AutoReturn?; How do I use AutoReturn?). ^f2
- Vendor-stated hazard: "Spot may make things worse by trying to autonomously navigate. It's very likely that AutoReturn will activate when there is poor or no communication to Spot, leaving it walking around unsupervised"; and "AutoReturn can potentially cause the robot to operate autonomously for unexpected distances. This can be dangerous for anyone nearby" (Why would I NOT want to use AutoReturn?; Using AutoReturn Safely). ^f3
- Interaction with E-stop: "AutoReturn does not bypass or modify the E-stop Service settings in any way. If that system's timeout is triggered, Spot will sit down and power off". A trapped robot "will continue to try and return, possibly until the battery drops below the operation threshold" (same section). ^f4
- Limits: a maximum-displacement parameter acts "as a radial limit". If no user is heard by the end, "Spot's normal comms loss behavior will begin" (Configuring AutoReturn; What happens when AutoReturn finishes?). ^f5

## Views

- **Boston Dynamics: use AutoReturn conservatively.** "Set the max displacement as low as possible" and "Keep the E-stop Service timeout as low as possible to limit the amount of time the robot is moving without Operator control" (Using AutoReturn Safely). ^v1
