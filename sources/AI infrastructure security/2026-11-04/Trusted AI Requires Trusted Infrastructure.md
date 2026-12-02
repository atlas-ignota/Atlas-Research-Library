---
type: "source"
kind: "report"
title: "Trusted AI Requires Trusted Infrastructure"
author: ["Eclypsium Research"]
issued: "2026"
publisher: "Eclypsium"
link: "https://eclypsium.com/wp-content/uploads/Trusted-AI-Requires-Trusted-Infrastructure.pdf"
accessed: "2026-11-04"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Trusted AI Requires Trusted Infrastructure

**Provenance.** Imported from dot escher 2026-11-04/Trusted AI Requires Trusted Infrastructure.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://eclypsium.com/wp-content/uploads/Trusted-AI-Requires-Trusted-Infrastructure.pdf).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "The model file does not need to change." (Demonstration: Runtime Model Modification, printed p.8). Controlled GH200 setup: DMA changes to runtime weights can leave the container, model hash and signed disk artifacts unchanged. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "These are not the default Linux settings" (same section, printed p.8). The direct DMA path required IOMMU passthrough and permissive PCIe isolation, rather than default Linux settings. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The result is therefore configuration-specific evidence of a live-state integrity gap, rather than proof that default deployments or all confidential-computing protections were defeated. ^v1

## Summary

Eclypsium's report distinguishes model-artifact authenticity from the integrity of model state currently executing in memory. In its controlled demonstration, a privileged infrastructure component changes live state after loading while the on-disk model, container and signed artifacts remain unchanged. The direct DMA route depends on IOMMU passthrough and permissive PCIe isolation; the report expressly says these are not default Linux settings and that stronger isolation removes that direct route. It also treats the DPU used for independent monitoring as security-critical. The result is therefore configuration-specific evidence of a live-state integrity gap, rather than proof that default deployments or all confidential-computing protections were defeated.

## Methods and limits

Selected PDF prose checked; no Figure 6 image inspection or independent test. Vendor account with privileged-component and configuration prerequisites; no default-configuration or confidential-computing defeat established.

**Import corrections.** Only year2026 is verified from PDF in this check;October29 announcement not independently fetched/read.
