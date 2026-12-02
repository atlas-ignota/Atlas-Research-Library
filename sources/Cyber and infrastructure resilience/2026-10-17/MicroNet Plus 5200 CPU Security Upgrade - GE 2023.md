---
type: "source"
kind: "report"
title: "Recommended Update for Aero Customers using Woodward MicroNet Plus 5200 CPU"
author: ["GE Gas Power"]
issued: "2023-03-23"
publisher: "GE Gas Power"
link: "https://www.gevernova.com/content/dam/cyber_security/global/en_US/pdfs/2023-03-23_Woodward_5200_CPU_Advisory.pdf"
accessed: "2026-10-17"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Recommended Update for Aero Customers using Woodward MicroNet Plus 5200 CPU

**Provenance.** Read GE's original one-page advisory. Document-history release date overrides the older copyright year.

**Who is behind it.** Joint GE/Woodward assessment; GE sells supported replacement controls. No public independent test report.

## Facts

- GE and Woodward assessed legacy CPUs, resulting in “the discovery of security issues” (Overview). The controller serves some GE aeroderivative customers. As of March 23, 2023; original vendor disclosure. ^f1
- The successor adds “encrypted communications” and “secure password authentication” (Remediation/Mitigation). Original vendor claims; the undisclosed legacy issues receive no CVE, attack prerequisite or physical-effect description here. ^f2

## Views

- GE and Woodward recommend migration to P1020 CPUs (Remediation/Mitigation). No quantified residual risk. ^v1
