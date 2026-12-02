---
type: source
kind: report
title: "Pro Series User Guide, version 1.6.0 v1"
author: ["FORT Robotics"]
publisher: "FORT Robotics"
link: "https://www.fortrobotics.com/hubfs/FORT%20Pro%20Series%20User%20Manual%201-6.pdf"
accessed: 2026-10-14
license: "Copyright 2023 FORT Robotics; restrictive proprietary-information notice."
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link","Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Pro Series User Guide, version 1.6.0 v1

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 3 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read overview, communication-timeout, operating-mode, reset and safety-processing sections. Printed page numbers below; not the entire 140-page manual. Copyright 2023 does not establish publication date.

## Who is behind it

Manufacturer integration manual for this configuration; behavior specification, not independent reliability testing.

Draft’s assessment: Manufacturer integration manual: strong for specified behaviour, not independently observed field reliability. Applies to this version/configuration, not automatically to Digit's announced FORT partnership.

## Facts

- On timeout, the receiver “turns off its outputs”. Page 2-3. Default Ethernet/Wi-Fi timeouts differ; physical response depends on equipment integration. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- After remote-controller power-off, autonomous machines “continue to operate”; supervised machines time out to the configured safe state. Page 4-6. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Automatic-reset machinery can “restart suddenly without warning” when the fault clears. Page 3-10. Manual-reset configurations require intervention. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

The manufacturer advises retaining timeout defaults and consulting the safety manager before changes. This is integration guidance, not a measured risk comparison. ^v1

Analyst: specify which link, operating mode, downstream safe state and restart policy before predicting consequences of central-service loss. The manual describes local supervision, not cloud-model inference failure. Physical stopping or safe posture still requires the equipment's own safety argument. ^v2

## Summary

The guide specifies wireless safety signaling through FORT endpoint controllers and a remote controller. Receivers enter their configured safe state when valid safety messages fail to arrive within the timeout, turning outputs off. Equipment response depends on the connected relays and downstream machinery. Controller power loss differs by operating mode: supervised machines time out, while machines already running autonomously continue. Reset behavior is also configuration-dependent, and automatic-reset arrangements may resume when faults clear. The manual therefore supports link-specific and mode-specific fault behavior, rather than a universal claim that loss of any central service stops a robot. Integrators must determine safe-state effects and restart policy for their machinery. The edition carries an explicit proprietary-information notice requiring written authorization for reproduction or transfer. Its public hosting does not authorize a library full text.

## Key numbers

- p2-3 defaults:Ethernet250ms; Wi-Fi500ms.

## Methods and limits

- No cloud-model fault analysis; integration-dependent.

## Source check — 2026-10-14

- f1: verified (Printed p2-3; PDF page23). Exact quotation and its immediate context hold. [Primary passage](https://www.fortrobotics.com/hubfs/FORT%20Pro%20Series%20User%20Manual%201-6.pdf).
- f2: verified (Printed p4-6; PDF page58). Exact quotation and its immediate context hold. [Primary passage](https://www.fortrobotics.com/hubfs/FORT%20Pro%20Series%20User%20Manual%201-6.pdf).
- f3: verified (Printed p3-10; PDF page48). Exact quotation and its immediate context hold. [Primary passage](https://www.fortrobotics.com/hubfs/FORT%20Pro%20Series%20User%20Manual%201-6.pdf).

- Set full-text: unavailable. Notice p.ii: 'EXCEPT AS SPECIFICALLY AUTHORIZED IN WRITING' (7-word excerpt); requires written permission for reproduction, transfer/use/disclosure. Copyright2023 does not establish issued date.

## Versions and access routes

- [Source edition / access route](https://www.fortrobotics.com/hubfs/FORT%20Pro%20Series%20User%20Manual%201-6.pdf).
