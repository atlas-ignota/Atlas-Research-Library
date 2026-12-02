---
type: source
kind: post
title: "Run Gemini anywhere, including on-premises, with Google Distributed Cloud"
author: ["Shirodkar, Vithal"]
issued: 2025-08-28
publisher: "Google Cloud Blog"
link: "https://cloud.google.com/blog/topics/hybrid-cloud/gemini-is-now-available-anywhere"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Run Gemini anywhere, including on-premises, with Google Distributed Cloud

**Provenance.** Read Google's August launch announcement, including deployment variants, safety, endpoint operation and selected customer statements. Located through official GDC searches.

**Who is behind it.** Vithal Shirodkar, VP/GM of Google Distributed Cloud. Product marketing with selected customer endorsements; these are not published independent evaluations of safety controls.

## Facts

- The release distinguishes "general availability of Gemini on GDC air-gapped" from connected preview (opening announcement). As of 2025-08-28; original vendor launch statement. ^f1
- Google advertises "AI-powered safety tools that automatically filter harmful content" (Transformative AI capabilities). Same date; vendor capability claim, no classifier names, compulsory settings or results. ^f2
- Google describes "A fully managed Gemini endpoint" in a customer/partner datacenter (Secure AI infrastructure). Same date; original vendor architecture description. The paragraph also advertises automatic updates without explaining each disconnected variant's workflow. ^f3

## Views

- Google argues the product resolves tension between sensitive-data protection and adoption of advanced AI. Selected customer endorsements discuss deployment and roadmap collaboration, not demonstrated safeguard performance. No quantified confidence is given. ^v1

## Summary

The announcement places Gemini in on-premises facilities while distinguishing a generally available air-gapped product from a connected preview. It claims automatic harmful-content filtering and a managed endpoint, plus customer-visible audit and access controls.

It does not enumerate filter models, specify whether settings are mandatory, describe developer access to misuse logs, or explain how an offline model's entitlement is revoked. The article discusses both variants together, so a general statement about a seamless update experience cannot establish an internet-based push mechanism for the air-gapped product.

For operation, the dedicated GDC terms are more specific: the foundation-model API is offered only within a Google-operated solution. The air-gapped security documentation separately describes infrastructure-operator download, validation and import of signed binaries. Those sources clarify ownership and workflow without converting the launch's safety claim into an independent result.

## Key numbers

- Announcement and air-gapped GA claim: 2025-08-28; connected was preview in the same announcement.
- No harmful-content filtering performance or coverage figures.

## Methods and limits

Corporate announcement, not a contract or model evaluation. Do not infer that customer traffic auditing gives Google access to prompt contents.
