---
type: source
kind: post
title: "ToolShell: a story of five vulnerabilities in Microsoft SharePoint"
author: ["Larin, Boris","Kucherin, Georgy","Savelyev, Ilya"]
issued: 2025-07-25
publisher: "Securelist / Kaspersky GReAT"
link: "https://securelist.com/toolshell-explained/117045/"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ToolShell: a story of five vulnerabilities in Microsoft SharePoint

**Provenance.** Original reverse engineering and laboratory testing by Kaspersky researchers, found while following patch-bypass reports. Read the exploit, both July patch analyses, and conclusions.

**Who is behind it.** Security-vendor researchers with technical access to detected artifacts and a SharePoint test installation. The article also promotes Kaspersky protection; no independent reproduction was performed in this run.

## Facts
- Researchers report bypassing the July fixes "by changing just one byte in the request" (introduction and §CVE-2025-53771). As of July 25, 2025; original test finding, not evidence that observed attackers used the bypass. ^f1
- The initial deserialization mitigation required administrators to "manually run a configuration upgrade" (§CVE-2025-49704). The authors say the relevant CVE guidance omitted that step. As of July 25; original patch/code analysis. ^f2

## Views
- The authors describe the July 20 validator change as "addressing the root cause" (§CVE-2025-53770), because it checks types rather than blocking only one control. This is their engineering judgment, without a general proof of completeness. ^v1

## Summary
The article separates a demonstrated authentication-patch bypass, the initial configuration-dependent deserialization mitigation, and the replacement validator. These supply concrete external tests of patch quality. They do not establish which variant caused each wild compromise or measure SFI's overall effectiveness.

## Key numbers
- One-byte request modification in the researchers' authentication-bypass test (f1); not a measured population statistic.

## Methods and limits
Patch comparison, code inspection and testing on the authors' installation. This run checked their report, not its exploit experimentally. [[SharePoint Under Siege - Eye Security corrected ToolShell account]] and CISA distinguish the original observed chain from bypass variants; that distinction is compatible with a laboratory bypass being real.
