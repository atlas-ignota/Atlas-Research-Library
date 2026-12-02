---
type: source
kind: post
title: "Azure OpenAI Service now authorized for all U.S. Government data classification levels"
author: ["Phillips, Douglas"]
issued: 2025-04-16
publisher: "Microsoft Azure Government Blog"
link: "https://devblogs.microsoft.com/azuregov/azure-openai-authorization/"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Delivery and accreditation of secure AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Azure OpenAI Service now authorized for all U.S. Government data classification levels

**Provenance.** Original Microsoft authorization announcement; read the launch and authorization chronology. Found by official-domain search for Azure OpenAI Secret/Top Secret. No DISA or Intelligence Community authorization package was obtained.

**Who is behind it.** Phillips is Microsoft's president/CTO for specialized, sovereign and private clouds, responsible for their engineering, strategy and operation (byline biography). Interested cloud vendor reporting its authorizations, not the authorizing agency or an independent assessor.

## Facts

- Microsoft dates the Secret approval to "In early February" 2025 and identifies DISA and "Impact Level 6 (IL6)" (authorization subsection). As of 2025-04-16; original vendor account of an external authorization. ^f1
- Top Secret authorization is separately dated "Earlier this year" and described as "operating in accordance with Intelligence Community Directive (ICD) 503" (same subsection). Same date; vendor account, no more exact date stated. ^f2
- September 2024 approvals for unclassified Azure Government are described separately as FedRAMP High and DoD IL4/IL5 (same subsection). Exact date fragment: "In September 2024". Same date; original vendor chronology; these approvals are not the Top Secret authorization. ^f3

## Views

- Microsoft expects these authorizations to accelerate mission innovation and efficiency. It supplies no measured safety outcome or quantified confidence. ^v1

## Summary

The announcement establishes a classified deployment route for OpenAI-developed models operated as a Microsoft Azure service. It distinguishes three approval boundaries rather than treating FedRAMP High as authorization to process classified data: unclassified Government service inclusion in September 2024, Secret IL6 in early February 2025, and a Top Secret approval sometime earlier in 2025.

Its technical-safety content is much thinner. Content safety appears among a portfolio of AI capabilities, but the post gives no classified-region classifier inventory, mandatory filter settings, prompt retention rule, abuse-review access, upgrade schedule or developer cutoff right. The authorization statements are Microsoft's report of agency decisions; the actual decision conditions and test evidence are absent.

Microsoft's general model data documentation says that Microsoft hosts these models and OpenAI cannot access customer prompts. That is useful context, but the public general pages do not establish every classified configuration. See [[Microsoft Foundry - Stored Content and Abuse Review Boundaries]] and [[Azure OpenAI content filters - Configurability and government requests]]. The separately announced OpenAI-operated DoW agreement should not be used as the contract for this older Microsoft-operated service.

## Key numbers

- IL6 Secret: early February 2025; Top Secret: unspecified date earlier in 2025; IL4/IL5 and FedRAMP High: September 2024 (authorization subsection).
- No safeguard performance measurements.

## Methods and limits

Vendor announcement, not an inspected authorization. The run did not obtain classified product documentation, customer amendments or a government safety evaluation.
