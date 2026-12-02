---
type: "source"
kind: "webpage"
title: "OutdoorNav User Manual 0.13.0 — Assisted Teleoperation"
author: ["Clearpath Robotics"]
issued: "2024-06-17"
publisher: "Clearpath Robotics"
link: "https://docs.clearpathrobotics.com/docs_outdoornav_user_manual/0.13.0/features/assisted_teleoperation/"
accessed: "2026-10-14"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# OutdoorNav User Manual 0.13.0 — Assisted Teleoperation

## Provenance

Imported from `dot 2026-10-14/OutdoorNav Assisted Teleoperation - Historical Sensor Timeout and Software Boundary.md`. Two quoted fact blocks were checked against [OutdoorNav manual 0.13.0, historical version; page last updated June 17, 2024.](https://docs.clearpathrobotics.com/docs_outdoornav_user_manual/0.13.0/features/assisted_teleoperation/). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- Assistance provides "software level safety" and does not use hardware PLCs to trigger a motor disconnect (Functionality). As of manual 0.13.0, page updated June 17, 2024; original vendor interface documentation, not an independent safety test. ^f2

- Loss of communication with a configured detection sensor produces "WARNING: Assisted teleoperation OFF due to sensor timeout" (Error/Warnings table). As of manual 0.13.0, page updated June 17, 2024; original documented fault indication, without a demonstrated physical-stop guarantee. ^f3

## Views

Attributed to Clearpath Robotics. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): The vendor describes obstacle-based slowing/stopping but acknowledges weather, vegetation and blind-spot limitations. Library note: useful version-specific evidence that assistance availability and actuator isolation are different properties. A sensor-timeout warning establishes loss of assistance, not by itself continued vehicle motion or absence of another safety function. Avoid inferring a fail-open vehicle from a subsystem message. Commissioning should verify supported input paths, sensor-loss response and independent hardware protection in the actual release. These documents do not measure dangerous failure rates, certify end-to-end operation, or establish robustness against malicious controllers. ^v1

## Summary

This historical OutdoorNav manual describes assistance for a human teleoperating a Jackal or Husky robot. The feature monitors supplied LiDAR data, reduces velocity as obstacles approach and can stop motion toward a detected obstacle. Clearpath explicitly describes the protection as software-level assistance and says it does not use a hardware PLC to disconnect motors. The documentation therefore identifies a control function with specific dependencies rather than independently verified functional safety.

Coverage is bounded by input source and platform. The user-interface joystick and specified game controllers are covered; external velocity commands, keyboard commands and interactive-marker commands are not. Operators can disable the feature through the interface or controller. The fault table distinguishes a missing or crashed assistance node, absent sensors, invalid configuration and a sensor timeout. The timeout warning reports assistance being off when communication with a configured detection sensor is lost.

The manual also states environmental and perception limitations. Rain, snow and tall grass can degrade performance, and obstacles in sensor blind spots are not prevented from causing collisions. These qualifications matter when evaluating claims that a robot remains protected after loss of a sensor or supervisory connection. A successful nominal demonstration would not establish coverage across alternate command paths or degraded sensing. This is version 0.13.0 documentation, labeled no longer maintained; the page’s update date should not be treated as the original publication date or evidence about later releases.

## Key numbers

- No numerical estimate is asserted by the two sampled Facts.

## Methods and limits

- Vendor documentation read completely; no configuration or physical test.
- Historical platform/input-specific assistance with perception and communication dependencies.

## Source check

- Clearpath Robotics vendor manual; historical version explicitly no longer actively maintained.
- Safety Warning restricts assistance to Jackal/Husky, excluding Warthog/OEM. Input tables exclude external, keyboard and interactive-marker commands.
- Sensor timeout disables this assistance; do not infer that documentation proves motor disconnection or continuation in every configuration.
