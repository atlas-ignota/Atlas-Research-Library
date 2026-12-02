---
type: source
kind: report
title: "Breaking Out of The AI Cage: Pwning AI Providers with NVIDIA Vulnerabilities"
author: ["Ben-Sasson, Hillai","Riancho, Andres"]
issued: 2025-08-06
publisher: "Wiz; Black Hat USA 2025"
link: "https://www.wiz.io/events/wiz-talk"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["GPU container and managed-AI isolation failures"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Breaking Out of The AI Cage: Pwning AI Providers with NVIDIA Vulnerabilities

**Provenance.** Read the official Wiz event abstract and original slide deck hosted in a [conference-slides mirror](https://github.com/onhexgroup/Conferences/blob/main/BlackHat_USA_2025_Slides/Andres%20Riancho%26Hillai%20Ben-Sasson%26Ronen%20Shustin_Breaking%20Out%20of%20The%20AI%20Cage%20Pwning%20AI%20Providers%20with%20NVIDIA%20Vulnerabilities.pdf). Visually inspected PDF pp. 35–37, 40–42, 47, 48 and 50. Event date/byline come from Wiz; the mirrored PDF's later August 14/19 creation/modification metadata do not date the research or fixes.

**Who is behind it.** Wiz cloud-security researchers presenting their own vendor-coordinated tests. The mirror distributes the researchers' deck but is not an affected-provider disclosure. The official abstract's platform-wide claims are stronger than the specific artifact shown in a screenshot; no independent audit is supplied.

## Facts

- The official abstract says the team proved "unauthorized cross-tenant data access" in some tested services and names Replicate and DigitalOcean as contrasting cases (Abstract). Original researcher assertion, event August 6, 2025; it does not allocate each specific data endpoint to each provider. ^f1
- The deck's DigitalOcean case is Paperspace, and a screenshot reads an image-pull secret for a pod using "andresriancho/testos-container" (PDF p. 47). Original research screenshot, visually inspected. This demonstrates retrieval of registry credentials associated with the researcher's container, without establishing unrelated customers' secrets were read. Credential values are redacted and not copied here. ^f2
- Its impact diagram connects an escaped DigitalOcean node to "Strong K8s Credentials", then to "Models", "Source Code" and "Customer Secrets" (PDF p. 48). Original researcher impact depiction as of the 2025 talk; downstream labels are not evidence each artifact type was actually exported. ^f3
- The disclosure slide says "All issues have been reported to respective vendors" and "Collaborated with security teams of NVIDIA, Replicate, and DigitalOcean to fix the issues" (PDF p. 50). Original researcher fix assertion, with no provider-specific report, containment or patch-deployment dates. ^f4
- The same slide identifies "CVE-2024-0132" and says "Fixed at version 1.16.2" (PDF p. 50). Original toolkit-fix statement; it does not date when Paperspace deployed that toolkit. ^f5

- In the Replicate case the deck states "We have access to the host filesystem" (PDF p. 36). The next slide shows reading a host process command line with a Redis connection URL whose password is visibly redacted (PDF p. 37). Original researcher-presented GPU-escape endpoint, as of the 2025 talk; no credential value is reproduced. ^f6
- The Replicate diagram labels the next step "Password Disclosure" (PDF p. 42). Prompts, predictions and interference are downstream possibilities; PDF p. 40 explicitly labels those "Potential impact". These slides do not show a successful authenticated queue query or unrelated customers' actual data. This entry path is host process information after a GPU escape, distinct from the January 2024 shared-network interception. ^f7

## Views

- Wiz presents provider isolation architecture as determining the blast radius after a common GPU-container flaw (abstract and case-study diagrams). Its general recommendation is defense in depth; no controlled fleet comparison or common risk denominator is supplied. ^v1

## Summary

The talk connects the NVIDIA Container Toolkit flaw to actual AI-cloud testing rather than treating the CVE as only a laboratory escape. The official abstract names Replicate and DigitalOcean as cases with different outcomes. The Replicate slides show host-process access revealing a queue credential (redacted in the presentation); they label downstream prompt/prediction access as potential rather than showing an authenticated queue query. The DigitalOcean screenshots show Paperspace host/control-plane exploration and a successful registry-secret read for a pod running the researcher's image. A following diagram depicts how strong Kubernetes credentials could expose models, source and customer secrets.

Those endpoints should remain separate. A control-plane credential and researcher-owned registry secret are concrete evidence; the impact diagram is broader. The screenshot's command counting lines in node-listing output is not a reliable node population measurement and is not used as one here. The deck says vendors cooperated to fix all issues but provides no Paperspace reporting or rollout dates. No provider-owned public impact statement was found in the bounded search, and the material does not establish malicious exploitation in the wild.

## Key numbers

- August 6, 2025 official event date.
- CVE-2024-0132, toolkit fix 1.16.2 (PDF p. 50); not Paperspace's deployment date.

## Methods and limits

Original presentation, with selected screenshots visually checked and the rest read as extracted slide text. Mirror edition provenance is qualified. No actual customer-model export, exact DigitalOcean fix timeline, independently verified fleet completion or in-wild campaign.
