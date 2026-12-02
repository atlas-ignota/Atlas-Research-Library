---
type: source
kind: article
title: "Vandværk hacket: Fjernadgang var ikke sikret godt nok"
author: ["Danske Vandværker"]
issued: 2025-01-24
publisher: "Danske Vandværker"
link: "https://danskevv.dk/nyheder/vandvaerk-hacket-fjernadgang-var-ikke-sikret-godt-nok/"
accessed: 2026-10-18
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Vandværk hacket: Fjernadgang var ikke sikret godt nok

**Provenance.** Complete incident account and direct interview with waterworks chair Jan Hansen, found through CFCS's Danish water-sector assessment. The live page retains its 24 January 2025 publication date but includes a later autumn-2025 ministerial visit. Read the incident narrative and numbered sequence, not linked guidance.

**Who is behind it.** Danish waterworks association interviewing its member, Tureby Alkestrup Vandværk. This is a named operator account with reasons to promote investment and reassure customers; no process logs or independent engineering analysis are published. No reuse grant was established; no full reproduction made.

## Facts

- A standard modem's port forwarding exposed pump control through VNC with a short PIN (Hackerangrebet kort fortalt: "VNC-viewer"). Reported 24 January 2025, concerning shortly before Christmas 2024; operator/association account. No credential value retained. ^f1
- First, pumps were set to "0 procent"; approximately 450 households lost water for approximately one hour (numbered sequence, point 1). Same report/event dates; original operator account, physical service effect. ^f2
- Next pressure was set to "100 procent"; a pipe burst and approximately 50 households lost water for about seven hours while repairs proceeded (point 2). Same report/event dates; original operator account, physical damage and service effect. ^f3
- Hansen reports supplier recovery in "3-4 timer" (Hvad skete der?). Same dates; pump-recovery endpoint, distinct from the seven-hour household outage. ^f4
- Repairs, leak tracing and new security equipment cost "flere hundrede tusinde kroner" (Tilbage i normal drift igen). Reported as several hundred thousand DKK, not an audited invoice total. ^f5

## Views

- Hansen recommends paying for secure remote access and purchasing cyber insurance; his reasoning is the repair burden and the waterworks' food-supply responsibility. This is operator advice, not a controlled comparison of VPN or insurance effectiveness. ^v1

## Summary

The operator describes two episodes near Christmas 2024. The first intervention reduced pump pressure to zero, briefly interrupting supply to about 450 households. The later intervention raised pressure to its maximum, burst a pipe and left about 50 households without water for around seven hours. Hansen also recounts an initial remote restart, followed the next day by alarms and a lockout that could not be cleared remotely or locally; the control supplier restored the pumps in three to four hours. These clocks describe different endpoints and should not be collapsed.

The waterworks had replaced a supplier-provided secure connection with a cheaper arrangement after misunderstanding reconnection charges for replacement phones and computers. It subsequently restored VPN access and bought computers restricted to work use. Hansen reports several hundred thousand kroner in remedial expense. These are direct testimony about changes made and costs incurred, with no invoices, packet captures or validation of the new access arrangement. The page itself does not attribute the attack to a named group; use the later DDIS statement for that assessment.

## Key numbers

- Approximately 450 households / one hour; approximately 50 households / seven hours (f2–f3).
- Three to four hours for supplier pump recovery; several hundred thousand DKK in combined costs (f4–f5).

## Methods and limits

Named operator interview and association reconstruction. Incident dated only shortly before Christmas 2024; exact days and group attribution absent. It is a 2025 publication about a 2024 event, not a new 2025 incident.
