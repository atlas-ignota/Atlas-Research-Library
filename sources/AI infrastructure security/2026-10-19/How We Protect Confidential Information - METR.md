---
type: source
kind: post
title: "How We Protect Confidential Information"
author: ["Chari, Kris"]
issued: 2026-02-17
publisher: "METR"
link: "https://metr.org/blog/2026-02-17-how-we-protect-confidential-information/"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Confidential access and security at external AI evaluators"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How We Protect Confidential Information

**Provenance.** Original evaluator policy, found by targeted searches and read in full from fetch-source. Controls are explicitly a February 17, 2026 snapshot. Full-text unavailable: plain "All rights reserved" and no reuse licence; footer says "© 2026 METR. All rights reserved."

**Who is behind it.** Kris Chari writes for METR, a nonprofit evaluator entrusted with nonpublic access. This is a self-description intended to assure partners, not an audit report. The page reports SOC 2 Type I certification without publishing its scope or auditor opinion.

## Facts

- Nonpublic model capabilities, evaluation timing and developer identity are restricted to directly involved researchers and codenames across "six confidentiality levels" (Confidentiality measures / Policy). As of February 17, 2026; original policy description. ^f1
- "Only researchers involved in a model’s evaluation can generate and see the model’s completions" (Setup). Same date; original asserted access rule. Secret per-evaluation code forks and transcript permissions also limit internal exposure. ^f2
- Model access uses "API endpoints are scoped within private VPCs" and "per-request token-based authorization" (Security measures / IAM). Same date; original control description. VPN access requires SSO; the central identity provider permits FIDO2 authentication and most services restrict devices. This establishes layered hosted-access controls, not evaluator custody of model weights. ^f3
- METR reports managed endpoints, application and browser-extension allowlists, SIEM collection, annual security testing and access reviews (Security measures); the exact phrase is "security testing and audits at least annually". Same date; original organisational claims, without underlying test results. ^f4

## Views

- METR says project siloing and codenames reduce inadvertent leaks and exposure after compromise (Setup). Its security claims offer no quantified residual risk or assertion that insider compromise is impossible. ^v1

## Summary

METR describes separate measures for conversational leakage and technical compromise. Confidentiality levels label Slack, documents and projects. The most restricted information about nonpublic models is shared only with staff performing that evaluation, and staff use an animal codename even when participants know the model identity. Onboarding includes mock questioning and background/reference checks. A log of slips and near-misses supports retrospectives.

The technical access boundary is more specific than an NDA: an authenticated VPN reaches internal infrastructure, endpoints are scoped to private cloud networks and an internal proxy authorizes each request. Researchers may only view transcripts for models they are permitted to access. These controls address credentials, completions and project information; they do not demonstrate that METR holds weights or that any model is air-gapped.

Endpoint management, executable and extension allowlists, selected client-side encryption, central logging and periodic access reviews are additional layers. The page's assurance language is limited: a SOC 2 Type I claim is not an externally available finding about sustained operating effectiveness. All measures are dated and subject to change. The later [[Update on Security at METR]] describes incidents and weaknesses that should be read alongside this snapshot rather than treated as proof that the policy worked in every service.

## Key numbers

- Six confidentiality levels; security testing/audits at least annually (Policy; Governance & Assurance; f1/f4).

## Methods and limits

Operator description, not direct observation of the private networks, access-control configuration or agreement schedules. No model-specific access tier, weight-custody inventory or exported-output audit is supplied.
