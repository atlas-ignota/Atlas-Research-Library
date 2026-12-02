---
type: source
kind: post
title: "Lost in Resolution: Azure OpenAI's DNS Resolution Issue"
author: ["Orlovsky, David"]
issued: 2025-06-03
publisher: "Palo Alto Networks Unit 42"
link: "https://unit42.paloaltonetworks.com/azure-openai-dns-resolution/"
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

# Lost in Resolution: Azure OpenAI's DNS Resolution Issue

**Provenance.** Read the complete original researcher article and disclosure timeline through fetch-source. Found through searches for later Azure AI cross-tenant research. Microsoft statements here are quoted by Unit 42; no separate provider incident disclosure was read.

**Who is behind it.** David Orlovsky is the Unit 42 researcher reporting the finding. Palo Alto Networks promotes its security-assessment and incident-response services in the article. The affected provider's authentication statement is a qualification of impact, not independent confirmation of demonstrated data theft.

## Facts

- Unit 42 created multiple service instances assigned the same special test domain through an API, although the UI enforced uniqueness (UI Versus API; Cross-Tenant DNS Resolution Issue). Exact demonstration wording: "Multiple OpenAI accounts using the same test.openai.azure[.]com endpoint." (Figure 3 caption). Original controlled configuration test, public June 3, 2025. ^f1
- The domain resolved to an external address that was "not an Azure IP address" (Cross-Tenant DNS Resolution Issue). Original DNS observation; this alone does not establish intercepted HTTP content, accepted TLS identity or co-tenant model access. ^f2
- Initial report: "Initial report to Microsoft Security Research Center (MSRC)" on October 28, 2024 (Disclosure Timeline). Acknowledgment is separately dated October 29. Original researcher chronology. ^f3
- Researcher-observed remediation: "Palo Alto Networks research team observed that the misconfiguration has been addressed" on October 30, 2024 (same timeline). Original observation, distinct from final case closure. ^f4
- Closure: "MSRC closed the case and stated that the issue has been resolved" on November 22, 2024 (same timeline). Original researcher report of provider response; publication followed June 3, 2025. ^f5
- Unit 42 quotes Microsoft saying "authentication mechanisms are consistently enforced across their systems to prevent unauthorized access" (Microsoft’s Response). Repeats the provider's private response, as of the June 3, 2025 article. It is not a public forensic no-exploitation finding. ^f6

## Views

- Unit 42 assesses possible HTTP interception, credential disclosure and service disruption for affected endpoint users (Executive Summary; Cross-Tenant DNS Resolution Issue). These are conditional consequences of misrouting, not demonstrated captures of another customer's traffic. ^v1

## Summary

The API allowed several Azure OpenAI instances to use a special domain that the portal normally required to be unique. DNS for that domain pointed outside Azure. Unit 42 demonstrated the shared configuration and resolution behavior, then described how an attacker listening for HTTP at the resolved address could potentially receive sensitive requests.

The source does not demonstrate capturing another customer's API key or content, defeating TLS, querying a private model or stealing weights. Microsoft's quoted response emphasizes authentication enforcement. Treating the headline's cross-tenant implications as completed account takeover would overstate the result.

The researcher reported the finding October 28, 2024, saw remediation October 30 and records MSRC closure November 22. Microsoft removed an A record used for internal activity; the domain subsequently resolved to legitimate Azure resources or no address. Public research appeared June 3, 2025. These are a useful independent observation and provider-closure chronology, but not a universal Azure deployment assessment.

## Key numbers

- October 28, 2024 report; October 29 acknowledgment; October 30 researcher-observed remediation; November 22 case closure; June 3, 2025 publication (Disclosure Timeline; header).

## Methods and limits

Controlled API/domain tests and DNS observations, plus researcher-quoted provider response. No actual customer data/model retrieval or malicious in-wild exploitation reported.

## Full-text availability

Unavailable: plain "All rights reserved" and no reuse licence. Footer: "Copyright © 2026 Palo Alto Networks. All Rights Reserved".
