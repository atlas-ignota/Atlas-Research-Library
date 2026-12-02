---
type: source
kind: post
title: "UNC3944 Targets SaaS Applications"
author: ["Mandiant"]
issued: 2024-06-13
publisher: "Google Cloud"
link: "https://cloud.google.com/blog/topics/threat-intelligence/unc3944-targets-saas-applications"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# UNC3944 Targets SaaS Applications

**Provenance.** Original incident-response account; help-desk, VM, coercion and ADFS sections read. Observation window spans roughly August 2023–June 2024.

**Who is behind it.** Google-owned commercial investigator; recordings inform social-engineering observations, but coercion evidence and victim dates are less specific.

## Facts

- Investigators analyzed "several forensic recordings" of help-desk impersonation (TTPs), enabling privileged-account/MFA resets. As of June 2024; original mixed-date investigations. ^f1
- ADFS targeting sought to "export the ADFS certificates" (ADFS Targeting). As of June 2024; original report, without a separately dated successful Golden SAML incident. ^f2

## Views

- Mandiant says evidence suggests credential coercion, including "physical harm to victims and their families" (Introduction). Qualified assessment, without a dated success or confidence measure. ^v1
