---
type: "source"
accessed: "2026-10-18"
areas: ["AI security and control"]
topics: ["Launch flight termination and range safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "An Autonomous Flight Safety System"
author: ["Bull, James B.","Lanzi, Raymond J."]
issued: "2007-09-24"
publisher: "NASA / American Institute of Aeronautics and Astronautics"
link: "https://ntrs.nasa.gov/citations/20080044860"
report-number: "NTRS 20080044860"
tier: 1
license: "Work of the US Gov. Public Use Permitted."
---

# An Autonomous Flight Safety System

## Provenance
Original NASA conference-paper PDF and NTRS record read. NTRS gives publication September 24, 2007 but associates the work with a November 18–20, 2008 conference; PDF discusses flights planned for 2008/2009 and has a 092407 template footer. Frontmatter preserves the catalogue's publication field; that date is not treated as verified dating of every statement. No DOI found on the document or NTRS record.

NASA autonomous flight safety - Architecture and disconnected rocket trials - Full text

## Who is behind it
Bull was chief engineer of the Wallops Research Range; Lanzi was a senior guidance/navigation/control engineer. NASA AFSS developers report their own design and prototype trials. Acknowledged support includes USAF, DARPA, NASA and Wallops. NTRS explicitly permits public use of this US government work.

## Facts
- The design supports range-authority-approved mission rules in a user-configurable file loaded before flight (§III, p.3): "mission rules established by Range Safety Authorities". As of the document's development stage; original architecture report, not a record of certified final implementation. ^f1
- Prototype rocket flights were "not connected to vehicle ordnance" (§VI, p.8). The first flew April 5, 2006 from White Sands; one processor's deliberately errant rules produced three destruct outputs while the other represented nominal rules (§VI.A). "it could not initiate any destruct actions" (p.8). Original development tests; physical stop efficacy was not tested. ^f2
- Second article flew on Falcon 1 from Reagan Test Site on March 21, 2007 (§VI.B, p.9). The vehicle did not reach orbit, but "Both processors issued ARM and FIRE functions" during anomalous behavior. Telemetry supported attribution to a moving-gate violation. Original prototype data; rules were constructed for the experiment and not coordinated with operational launch-range rules. ^f3
- A possible interference issue caused the separate experimental TDRSS transmitter to fly powered off; some detailed processor data were consequently unavailable (§VI.B, p.9). Exact anchor: "fly with the LCT2 powered off". Original test limitation and preflight decision, not an in-flight FTS shutdown. ^f4
- Reliability of "99.9% with a 95% confidence level" appears among design features (§III, p.3), while certification/tailoring is still prospective (§VII, p.12). As of the document; requirement/goal, not empirical success fraction from the two flights. ^f5

## Views
- Bull and Lanzi argue that onboard sensors and configurable rules can replicate MFCO decisions, reduce dependence on ground assets and shorten decisions for rapid hazards (§§I–III). They recognize GPS blockage/jamming and use inertial navigation as a complementary source. ^v1

## Summary
The paper bridges conceptual autonomy and operational adoption. It describes redundant onboard navigation, processors and voting, with mission-specific rule files implementing familiar range concepts such as boundaries, gates and remaining safe flight time. Safety authorities still choose the rules; the onboard machinery evaluates them during flight. Stand-alone, handover and backup operating modes are considered.

The empirical evidence is two developmental rocket flights, explicitly disconnected from ordnance. In the 2006 sounding-rocket trial, nominal and intentionally errant rule sets ran in separate processors; three programmed violations elicited three command outputs. In the 2007 Falcon 1 trial, both processors issued termination functions during an actual anomalous trajectory. These are demonstrations of sensing, interpretation and command generation. They do not show that an installed destructive chain broke up a failing vehicle quickly enough to contain debris.

The development process also exposes integration limits: suspected interference led to disabling an experimental telemetry transmitter before launch, and vibration concerns required hardware work. Certification and transfer to commercial manufacture remained future steps. The paper's 99.9%-at-95%-confidence statement is an intended design property, not a measured rate. Its catalogue date conflicts with the conference and prospective dates in the document, so the chronology should be cited using the explicit test dates rather than inferring all development status existed by September 2007.

## Key numbers
- April 5, 2006 and March 21, 2007 disconnected developmental flights (§VI; ^f2–^f3).
- Three intentionally triggered outputs in the first flight; no live ordnance connection (^f2).
- 99.9%/95% is a design feature, not a test-derived success fraction (^f5).

## Methods and limits
Developer-authored engineering paper; limited telemetry for the second processor in Falcon 1. No confirmed physical termination times or failure-on-demand denominator.
