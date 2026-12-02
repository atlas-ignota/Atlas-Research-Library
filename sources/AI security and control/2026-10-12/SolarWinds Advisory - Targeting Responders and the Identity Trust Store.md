---
type: "source"
kind: "report"
title: "Advanced Persistent Threat Compromise of Government Agencies, Critical Infrastructure, and Private Sector Organizations"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2020-12-17"
publisher: "CISA"
link: "https://us-cert.cisa.gov/ncas/alerts/aa20-352a"
report-number: "AA20-352A"
accessed: "2026-10-12"
tier: 2
areas: ["AI security and control"]
topics: ["Compromised incident-response channels and identity trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Advanced Persistent Threat Compromise of Government Agencies, Critical Infrastructure, and Private Sector Organizations

**Provenance.** Read CISA's original [December 17 GovDelivery bulletin](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/2b1b32d), not all later advisory revisions. Found by tracing a quoted responder-targeting claim to its original agency source.

**Who is behind it.** CISA reports its own incident-response observations during the SolarWinds investigation; initial-access discussion also cites FireEye and Volexity, whose underlying reports were not read here.

## Facts

- CISA observed targeting of "email accounts belonging to key personnel, including IT and incident response personnel" (User Impersonation; December 17, 2020). Original agency response observation. ^f1
- It describes signing-certificate compromise producing "unauthorized but valid tokens" usable against trusting hosted services (User Impersonation; December 17, 2020). Original agency mechanism account. ^f2

## Views

- CISA recommends protected planning, out-of-band distribution of the operational-security plan, a critical-contact call tree and treating the entire identity trust store as compromised after administrative/SAML abuse (Operational Security; Mitigations). Recommendations, not audited adoption. ^v1

## Summary

The original bulletin connects targeted responder email with forged identity tokens and operational-security guidance. It warns that recovery from administrator or SAML compromise requires considering the whole trust store. The responder-targeting statement comes from CISA's response work, rather than a generic security checklist.

**Library inference.** This is a useful foundation for asking what a responder identity actually proves. A valid token demonstrates acceptance by a relying service; it does not demonstrate that the legitimate person requested it if the signing authority is compromised. A response channel depending on the same authority inherits that uncertainty.

Planning confidentiality and command authenticity are related but distinct. Preventing an attacker from reading a containment plan protects surprise. Preventing an attacker from issuing an apparently legitimate instruction protects decision integrity. A channel can succeed at one while failing at the other. An exercise should score both outcomes independently.

The guidance also implies that a fallback plan must be available before ordinary channels become suspect. That design inference does not establish that any particular organization implemented the proposed call tree or out-of-band distribution. The document is strongest on observed targeting and the need to reconsider inherited trust.

The bulletin was published during an evolving investigation. It should be cited as contemporary evidence rather than as a complete final account of every SolarWinds victim. The source does not quantify how often attackers read response plans or prove that observed email access changed a specific containment outcome.

## Key numbers

- December 17, 2020 edition is the version read; no responder-targeting incidence rate.

## Methods and limits

Agency operational observations plus cited investigations. No named responder-mailbox case or pre/post intervention result in the passages read.
