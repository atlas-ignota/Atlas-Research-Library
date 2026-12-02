---
type: "source"
kind: "webpage"
title: "OutdoorNav User Manual 2.3.0 — Safety"
author: ["Clearpath Robotics"]
issued: "2026-06-08"
publisher: "Clearpath Robotics"
link: "https://docs.clearpathrobotics.com/docs_outdoornav_user_manual/safety/"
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

# OutdoorNav User Manual 2.3.0 — Safety

## Provenance

Imported from `dot 2026-10-14/OutdoorNav Safety - WiFi Loss Does Not Imply a Navigation Stop.md`. Two quoted fact blocks were checked against [OutdoorNav manual 2.3.0 Safety page, mutable current URL; last updated June 8, 2026.](https://docs.clearpathrobotics.com/docs_outdoornav_user_manual/safety/). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- Configured autonomous operation "will continue navigation" if WiFi disconnects or leaves range; the Web UI may lose the ability to issue stop commands or new missions (Safety Awareness). As of page update June 8, 2026, accessed October 14, 2026; original vendor statement about current configurations, not a field measurement. ^f1

- Loss of connection to the base station removes RTK corrections and can "decrease the accuracy" of GPS, degrading path following (Safety Awareness). As of June 8, 2026, accessed October 14, 2026; original documented degradation pathway. ^f2

## Views

Attributed to Clearpath Robotics. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Clearpath recommends application-specific risk assessment and hardware safety integration. Library note: useful primary counterexample to equating lost networking with safe shutdown. Distinguish operator WiFi, positioning corrections, safety-remote connectivity and cloud inference; this page does not test the latter. Continued navigation is a stated operating behavior, not proof of unsafe behavior under every disconnection. Evaluate actual hardware, configuration, stopping behavior and restart requirements before transferring conclusions. The warning establishes neither failure probability nor resistance to malicious control. Pair with independently verified safety-controller documentation rather than infer a whole-system guarantee. ^v1

## Summary

The current OutdoorNav safety page states that losing WiFi does not necessarily halt autonomous navigation. In its documented configurations, the robot continues navigating while the web interface may temporarily lose functions such as issuing a stop command or assigning a new mission. Loss of the base-station link also prevents reception of RTK corrections, potentially reducing GPS accuracy and path-following performance. These are distinct consequences: the communication failure affects both remote control access and localization quality.

Clearpath situates those behaviors within a supervised-use model. A trained operator must monitor autonomous operation, and the page recommends a wireless emergency-stop device. It does not guarantee the safety or reliability of software or non-safety-rated hardware. Other limitations include the lack of negative-obstacle detection, sensor degradation in adverse weather, and disabled obstacle detection during docking and undocking. Site-specific hazards and attachments may require additional assessment and engineered safeguards.

The page is primary evidence that a disconnected interface and a stopped physical system are different endpoints in at least one documented robot configuration. It supports questions about which control channel survives a network failure, whether localization degrades, and who can still intervene. It does not supply measured latency, a verified emergency-stop coverage map or evidence that every deployment uses the recommended hardware. The URL serves current documentation and is mutable, so the version and page update date need to accompany quotations; its statements should not be extrapolated to other platforms or releases.

## Key numbers

- No numerical estimate is asserted by the two sampled Facts.

## Methods and limits

- Official vendor safety/interface account; no measured stop latency or deployment audit.
- Current configurations, mutable URL and dependence on separate emergency-stop arrangements.

## Source check

- Clearpath vendor safety manual, no independent reliability testing supplied.
- Important Safety Information disclaims guaranteed reliability of software/non-safety-rated hardware. Trained monitoring required at all times; wireless emergency stop recommended.
- Page warns about absent negative-obstacle detection, adverse weather and disabled obstacle detection during docking/undocking.
