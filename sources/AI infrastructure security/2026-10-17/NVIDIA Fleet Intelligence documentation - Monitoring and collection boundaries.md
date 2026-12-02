---
type: "source"
kind: "webpage"
title: "NVIDIA Fleet Intelligence Documentation"
author: ["NVIDIA"]
publisher: "NVIDIA Documentation"
link: "https://docs.nvidia.com/fleet-intel/overview/"
accessed: "2026-10-17"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NVIDIA Fleet Intelligence Documentation

## Provenance
Read the current overview, [agent overview](https://docs.nvidia.com/fleet-intel/agent/overview/) and [data-collection rationale](https://docs.nvidia.com/fleet-intel/data-collection-rationale/) on October 17, 2026. No issuance date displayed; omitted. These pages form the same product documentation, rather than independent studies. The site contains a banner aimed at AI agents; that instruction text was excluded from the note.

## Who is behind it
NVIDIA documents its own service. Its claims establish published functionality and permissions, not independently audited behavior or deployment scale.

## Facts
- Agent documentation labels operations "Read-only operations, no system modifications" and supports "File Export (Offline Mode)" (agent overview, Key Features/Export Formats, current agent v1.5). As of access date; original vendor documentation, not an execution test. ^f1
- The collection rationale lists "Public IP address" and "Primary private IP address" (Machine Metadata, separate labeled rows). As of access date; original documented fields, without claiming payload collection or secure geographic proof. ^f2

## Views
- NVIDIA presents the service as inventory, integrity and health monitoring, and calls the agent suitable for continuous datacentre operation (service/agent overviews). This vendor assessment and its published offline/telemetry options do not show mandatory geographic reporting was deployed or independently tested. ^v1
