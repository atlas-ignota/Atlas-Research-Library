---
type: "source"
author: ["Sapir, Mashav","Katz, Uri","Moshe, Noam","Brizinov, Sharon","Preminger, Amir"]
publisher: "Claroty Team82"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Compromised incident-response channels and identity trust"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Evil PLC Attack: Weaponizing PLCs"
issued: "2022"
link: "https://web-assets.claroty.com/resource-downloads/team82-evil-plc-attack-research-paper-1661285586.pdf"
tier: 1
---

# Evil PLC Attack: Weaponizing PLCs

**Provenance.** Original report and GE showcase read; [companion post](https://claroty.com/team82/research/evil-plc-attack-using-a-controller-as-predator-rather-than-prey) is the same work. Complete reproduction permission was not established.

**Who is behind it.** Original researchers at an OT-security vendor selling defenses; independent of GE.

## Facts

- The laboratory used “GE Mark VIe Controller (model: IS220UCSAH1A)” (p.25), plus real ToolboxST software. As of 2022; original hardware experiment. ^f1
- “The exploit was successful and the engineer’s machine is now infected with our fake ransomware.” (p.43). Original demonstration of controller-to-engineering-workstation compromise; no operating plant or physical turbine. ^f2

## Views

- Team82 proposes propagation through engineers/integrators who service multiple controllers. That wider scenario was not a demonstrated generating-fleet compromise. ^v1

## Summary

Poisoned project metadata compromises the workstation when the engineer uploads from an already-controlled PLC. This supplies concrete evidence for a shared engineering-trust pathway. CISA's [ICSA-22-025-01](https://raw.githubusercontent.com/cisagov/CSAF/develop/csaf_files/OT/white/2022/icsa-22-025-01.json) confirms ZipSlip CVE-2018-16202 fixed in ToolboxST 7.8.0; a separate XXE fix is 07.09.07C. The report's p.39 advisory reference is inconsistent; the agency record resolves the fix mapping.

## Key numbers

- Real Mark VIe controller; no tested generating-fleet count.

## Methods and limits

Laboratory code execution; no PPRO/VIeS bypass or protection-reconfiguration experiment.
