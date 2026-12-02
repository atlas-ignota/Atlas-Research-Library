---
type: source
kind: webpage
title: "Cyber Verification Program"
author: ["Anthropic"]
issued: 2026
publisher: "Anthropic"
link: "https://support.claude.com/en/articles/14604842-cyber-verification-program"
tier: 2
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","AI deployments outside operator control","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cyber Verification Program

**Provenance.** Read the live help article, explicitly updated October 2026, including eligibility, platform availability and security/retention exceptions. Day of update is not supplied.

**Who is behind it.** Anthropic administers the program and chooses eligible customers. Provider safety claims are not an independent access audit.

## Facts

- Applications require identity/organization details, a security-work description and control attestation (How to apply). "Apply once per organization." As accessed 2026-10-12; original requirements. ^f1
- Defense Access has a future migration deadline: "December 15, 2026" (Security controls). Meanwhile MFA is required and API keys expire every seven days. Same date; original transitional policy, not a current ban on all keys. ^f2
- The default monitoring design states "requires data retention" (Existing members), with specified temporary ZDR exceptions and cloud/platform conditions. Same date; original policy, not universal retention across all Claude traffic. ^f3

## Views

- Anthropic argues identity, organization, environment and security requirements help distribute advanced cyber capability safely (Eligibility). No effectiveness estimate is given. ^v1

## Summary

The program links access to especially capable cyber models and reduced classifier blocking to an identified individual or organization, a declared security purpose and security controls. It reaches first-party API access and selected partner platforms, with platform-specific enrollment. Individual applicants can obtain Defense Access; higher tiers are organization-only. The page distinguishes continued general model access from program privileges.

This is a narrower and more concrete intervention than a general assumption that API payment authenticates an operator. Verification at an access grant could make a privileged customer accountable. Ongoing MFA, short credential lifetimes, reviewable grants and monitoring add later opportunities to intervene. None alone demonstrates that a verified principal still directs every delegated computation.

A control comparison should record coverage by model, capability, provider and access channel. It should also distinguish requirements already in force from the December migration deadline and note retention exceptions. Otherwise an analyst could overstate both human authentication and monitoring.

The missing empirical endpoint is whether an operator-free continuation using legitimately obtained authority is recognized and stopped. A program can deny a fresh applicant without proving detection of an abandoned account or delegated credential.

## Key numbers

- Seven-day transitional API-key expiry; 2026-12-15 migration deadline (Security controls; ^f2).

## Methods and limits

Documentation review only. No application, grant or runtime test. Page changes can alter platform coverage.
