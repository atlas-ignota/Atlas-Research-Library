---
type: source
kind: report
title: "How to prepare for and plan your organisation's response to severe cyber threat: a guide for CNI"
author: ["National Cyber Security Centre"]
issued: 2026-01-28
publisher: "UK National Cyber Security Centre"
link: "https://www.ncsc.gov.uk/collection/how-to-prepare-and-plan-your-organisations-response-to-severe-cyber-threat-a-guide-for-cni"
report-number: "Version 1.0"
accessed: 2026-10-17
license: "Text: Open Government Licence v3.0; photographs and infographics excluded"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How to prepare for and plan your organisation's response to severe cyber threat: a guide for CNI

**Provenance.** Found through ASD CI Fortify's international references. Read the official landing page and PDF context, §§3.3–3.4, appendix and licence; checked document start/end and pagination. Other sections were skimmed for scope, not independently evaluated. PDF: https://www.ncsc.gov.uk/sites/default/files/documents/ncsc-how-to-prepare-for-and-plan-your-organisation-s-response-to-severe-cyber-threat-a-guide-for-cni.pdf .

**Who is behind it.** UK government cybersecurity authority advising CNI leaders, engineers and regulators. Prescriptive crisis preparation; no controlled effectiveness study or operator adoption survey.

## Facts

- Network isolation is framed as an "extreme option" when robust data-flow controls are absent (§3.3.2,printedp.21). As of January28,2026; original guidance, not an isolation order. ^f1
- Operators should agree vendor disconnection conditions and prepare both site-specific and large-scale isolation plans; NCSC expressly flags "losing visibility of logging and monitoring" (p.21). Same date; original planning requirement/recommendation, not measured loss. ^f2
- A third strategy combines site isolation with "hardware enforced trusted communications" (p.22), alongside whole-site and application/service isolation (p.21). Same date; original design alternatives. ^f3
- NCSC calls for rehearsing measures implementable "without risk of inadvertently blocking access to critical functions" (§3.4,p.23), including OT continuity, manual processes and alternative communications. Same date; original exercise recommendation, not a published test result. ^f4

## Views

- NCSC argues that full isolation may be impractical or unsustainable. Earlier investment in segmentation, access controls and hardware boundaries can retain visibility and continuity; business-critical data flows and monitoring still require design during islanding (p.22). Qualitative engineering judgment without a quantified confidence estimate. ^v1

## Summary

The guide places isolation inside an organization-wide strategy for a more severe threat environment. Its three approaches operate at different boundaries: sites, individual applications/services and sites joined only through trusted hardware-enforced channels. A local-control proposal should therefore specify what boundary is closed and which dependencies survive.

For this question, the key contribution is the explicit observation cost: isolation can remove centralized logging and monitoring. The recommended remedy is advance design of permitted flows, independent critical functions and practical/rehearsed actions, rather than assuming that disconnection alone preserves service. Multisite plans must address the possibility that a common infrastructure component lets an attacker move across sites. The guide also asks operators to negotiate acceptable connection drops with vendors before a crisis.

These are preparation recommendations. The source supplies no measured decision-to-isolation time, number of utilities capable of islanding, completed deployment or named incident outcome. A guide calling for exercises is not evidence that such exercises have occurred.

## Key numbers

- Three isolation strategies (§3.3.2,pp.21–22); no latency target.

## Methods and limits

Cross-sector government guidance with planning examples. Network islanding here means communications isolation, not necessarily electrical islanding of a power system.
