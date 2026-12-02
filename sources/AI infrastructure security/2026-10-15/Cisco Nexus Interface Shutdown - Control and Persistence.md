---
type: source
kind: webpage
title: "Cisco Nexus 9000 Series NX-OS Interfaces Configuration Guide, Release 9.3(x) — Configuring Basic Interface Parameters"
author: ["Cisco"]
issued: 2022-03-28
publisher: "Cisco"
link: "https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/93x/interfaces/configuration/guide/b-cisco-nexus-9000-nx-os-interfaces-configuration-guide-93x/b-cisco-nexus-9000-nx-os-interfaces-configuration-guide-93x_chapter_01110.html"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cisco Nexus 9000 NX-OS — Configuring Basic Interface Parameters

## Provenance
Read the complete Shut down and activate interfaces procedure in the official Release9.3(x) guide. Page last updated March 28, 2022. The issue date above records that page revision. Found through switch containment searches.

## Who is behind it
Cisco explains its own network operating system. Supported configuration behavior, without hostile-host trials or guarantees across switch families.

## Facts
- Administrative shutdown disables the selected interface; "routing protocols exclude it from updates" (Shut down and activate interfaces, opening paragraph). Original vendor documentation, March 2022 revision. ^f1
- The procedure separately enables the port with "no shutdown" (Step 5) and optionally persists settings using "copy running-config startup-config" (Step 8). Same edition; original procedure. ^f2

## Views
Library inference: a separately administered switch can disable the selected host link despite compromised host networking. Persistence, all alternate links, switch management integrity and the authority to reverse the setting remain separate conditions. No measured isolation latency. ^v1
