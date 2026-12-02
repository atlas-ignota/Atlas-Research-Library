---
type: source
kind: article
title: "EDR killers explained: Beyond the drivers"
author: ["Souček, Jakub"]
issued: 2026-03-19
publisher: "ESET WeLiveSecurity"
link: "https://www.welivesecurity.com/en/eset-research/edr-killers-explained-beyond-the-drivers/"
tier: 3
bib: page
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: unreviewed
standing: noncanonical
---

# EDR killers explained: Beyond the drivers

## Provenance
Read ESET's introduction, landscape, vulnerable-driver discussion and IOC table; found while corroborating Ontinue's AMD PDFWKRNL.sys attribution. Native table row was checked by the reading agent.

## Who is behind it
Endpoint security vendor drawing on its telemetry and incident investigations. Proprietary coverage and an interest in EDR defenses; sampling period and representativeness are not specified.

## Facts
- ESET says its research is "grounded in ESET telemetry and incident investigations" (Introduction). As of March 2026; original observational basis. ^f1
- Its IOC row identifies data.sys as a "USB-C Power Delivery Firmware Update Utility vulnerable driver" with detection Win64/VulnDriver.AMD.E (Indicators of compromise). SHA-1 F329AE0FDF1E198BEA6BA787E59CB73F90714002 matches Ontinue's later PDFWKRNL.sys record. Same date; original sample identification, cross-source comparison by this review. ^f2
- The landscape totals 54 BYOVD tools using 35 drivers among almost 90 active EDR killers. Anchor: "54 of these are BYOVD-based" (landscape). Same date; original ecosystem count, not AMD-specific prevalence. ^f3

## Views
ESET recommends examining EDR-killer implementation and deployment context beyond driver names; no quantified confidence or GPU containment assessment. ^v1

## Control and evidence limits
Host-kernel BYOVD evidence. No malicious CUDA/HIP kernel, persistence-through-reset, or state-retaining forced-stop experiment. Shared sample identity does not constitute two different GPU-residency mechanisms.
