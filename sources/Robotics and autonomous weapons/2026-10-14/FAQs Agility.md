---
type: source
kind: webpage
title: "FAQs | Agility"
author: ["Agility Robotics"]
publisher: "Agility Robotics"
link: "https://www.agilityrobotics.com/faq"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification","Robot behaviour under latency and loss of link","Real-time robot inference and network delay"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# FAQs | Agility

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read operations, networking and safety sections. Undated; certification report uninspected.

## Who is behind it

Manufacturer FAQ; promotional safety/design claims lack independently read certification evidence.

Draft’s assessment: Promotional manufacturer account. Safety and certification claims need independent corroboration.

## Facts

- Production Digit follows “pre-designated workflows”; the page describes cloud-based Arc task coordination and internet-connected industrial Wi-Fi. Autonomy and infrastructure questions. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- The safety section describes a dedicated safety PLC and “CAT1 controlled stop” before removing power. Built-in safety features question. This is an advertised controlled sequence, not proof of safety after abrupt power loss. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Deployed operation uses a “restricted-access workcell” with barriers and interlocks. Workcell question; do not substitute anticipated Digit 5 capabilities for this description. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Agility presents layered controls and third-party field evaluation as evidence of commercial readiness. Give moderate weight to design descriptions, low to unqualified safety claims without certificates and test scope. ^v1

Analyst: these sections do not identify the timeout, task-completion policy or restart conditions after Arc connectivity disappears. Dedicated safety control therefore does not establish that losing a cloud service always stops the robot. Request a version-specific fault-response specification before closing that agenda question. ^v2

## Summary

Agility describes production Digit as autonomous within predefined workflows, coordinated through a cloud platform connecting robots and facility systems. Industrial Wi-Fi with internet access is an infrastructure requirement. The current workcell account specifies perimeter barriers and interlocks, separating robot operation from floor traffic. A dedicated safety controller supervises safety independently of main tasks. An externally triggered category-one stop is described as actively braking to a stable posture before power removal. That sequence supports a specific controlled-stop claim, rather than behavior under every power or connectivity fault. The page mixes deployed operation with broader capabilities and training descriptions, so future configurations should not replace the workcell specification. Although it discusses networking and safety, it does not specify Arc-loss timeout, completion of in-progress tasks or restart conditions. Those questions require a version-specific fault-response document.

## Key numbers

- Infrastructure: internet-connected industrial Wi-Fi.
- Safety: dedicated PLC and CAT1 stop.

## Methods and limits

- Undated vendor account; Arc loss behavior unspecified.

## Source check — 2026-10-14

- f1: verified (Is Digit autonomous or driven by a human?). Exact quotation and its immediate context hold. [Primary passage](https://www.agilityrobotics.com/faq).
- f2: verified (Built-in safety features, Hardware & System Safety Controls). Exact quotation and its immediate context hold. [Primary passage](https://www.agilityrobotics.com/faq).

## Versions and access routes

Draft edition title: FAQs — Agility Robotics. The canonical title above follows the bibliography helper; this is retained as an edition/metadata difference.

- [Source edition / access route](https://www.agilityrobotics.com/faq).
