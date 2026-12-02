---
type: "source"
kind: "report"
title: "Smart Communication: SWT 3000 Teleprotection, Equipment Manual"
author: ["Siemens AG"]
issued: "2022"
publisher: "Siemens AG"
link: "https://support.industry.siemens.com/cs/attachments/109808704/SWT3000_EquipmentManual_C615-2.pdf"
report-number: "C53000-G6040-C615-2; Edition 04.2022; product V3.7 and higher"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Smart Communication: SWT 3000 Teleprotection, Equipment Manual

## Provenance
April 2022 Siemens equipment manual, cover and §§2.12–2.13 (pp.78–85) read from the official support PDF. Found through teleprotection remote-configuration searches. No full text: the cover says disclosure/duplication/distribution are "not permitted, unless authorized in writing".

## Who is behind it
Siemens manufactures the teleprotection equipment. Primary source for supported functions, threat assumptions and specified controls; a supplier's own manual is not an independent penetration test or a report of an exploited vulnerability. Findings apply to the cited version/options.

## Facts
- Siemens' modification threat includes a "lost or unwanted command, or change the device configuration" when an unauthorized entity changes commands or remote-monitoring messages (§2.12.2, p.79). Original vendor threat model, April 2022, read 2026-10-17; not an observed attack. ^f1
- Remote monitoring supports far-end configuration using PowerSys over the Ethernet connection (§2.12.4, p.81). Exact section label: "RM Transmission". Original feature description: the interstation link can also carry configuration authority, rather than only protection bits. ^f2
- "If HMAC-SHA256 is enabled, the command transmission time is prolonged for about 1.5 ms." (§2.12.2, p.80). Siemens also states that this authentication applies to packet transport, not the alternate analog/TDM path. Original product specification, not a benchmark independently replicated here. ^f3
- The manual specifies packet-path quality supervision and, when available/configured, secondary-path use after connection loss (§2.12.6, p.82). Exact section label: "Line Quality Supervision". Original product behavior; the relay scheme's response to total channel failure is not determined by this alone. ^f4

## Views
- Siemens identifies manipulation, replay, delay and reordering as communications threats and provides authentication/anti-replay controls (§2.12.2, pp.79–80). Authentication adds timing cost and does not establish availability of a delayed/dropped path. ^v1
- Library inference: assess the engineering/configuration plane alongside the trip-signal plane. Remote configuration is supported here, but network exposure, authorization, enabled services and the consequences of a changed mapping require a site-specific review. ^v2

## Summary
The manual documents a concrete teleprotection product with packet transport and remote engineering capabilities. Protection command messages and remote-monitoring messages share a communications architecture, and PowerSys can configure the far-end device through that link. Software reach is therefore a specified feature of at least this equipment/configuration, not merely a generic inference from use of fibre or Ethernet.

Siemens explicitly distinguishes threats to authenticity from threats to availability and timing. Altered messages can produce unwanted or lost commands and change configuration. Replay and reordering are additional concerns. The specified packet authentication and anti-replay mechanisms help against some of these threats, while adding a stated approximate 1.5-ms transmission delay. The security mechanism described for packet transport does not extend unchanged to analog/TDM alternative transport.

Channel-quality supervision and secondary-path selection can preserve communications when a path is lost, provided a suitable alternative exists. Neither this switch nor authentication proves the protection remains secure and dependable under every fault. Which line trip is inhibited or asserted depends on whether the relay uses direct transfer trip, permission, blocking or another arrangement and on local supervision.

The source establishes product functions and a vendor threat model, not a public exploit or field compromise. It should support exact-equipment questions about remote configuration permissions, service enablement, path-specific security and failover timing rather than a claim that teleprotection is universally remotely bypassable.

## Key numbers
- Approximate 1.5-ms added transmission time with the cited HMAC feature (p.80; f3), product/edition-specific.

## Methods and limits
Selected manual sections read; no configuration changed, security tested, credentials recorded or exploit procedure developed. No claim that copper, fibre or microwave media themselves accept software commands; endpoints and network devices supply the configurable functions.
