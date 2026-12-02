---
type: "source"
kind: "webpage"
title: "Managed compute in Microsoft Foundry (preview)"
author: ["Microsoft"]
issued: "2026-10-08"
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/foundry/concepts/managed-compute-overview"
accessed: "2026-10-13"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Managed compute in Microsoft Foundry (preview)

**Provenance.** Current product documentation found by checking the deployment boundary for open models; updated October 8, 2026.

**Who is behind it.** Microsoft documents its own preview. Useful scope disclosure; no independent deployment or safeguard audit.

## Facts

- Open-source models run on dedicated GPUs under Microsoft-managed runtimes (opening). The preview explicitly states: "Built-in Azure AI Content Safety filters aren't part of the managed compute data path in public preview" (Limitations). As of 2026-10-13; original disclosure. ^f1
- Catalog screening excludes loading "untrusted code" (Supported models). Same as-of date; original artifact-security description. This concerns code execution during loading, not harmful model behavior. ^f2

## Views

- Microsoft recommends calling Content Safety APIs from the application when filtering is needed (Limitations), and discourages production use of the preview (opening notice); confidence unquantified. ^v1
