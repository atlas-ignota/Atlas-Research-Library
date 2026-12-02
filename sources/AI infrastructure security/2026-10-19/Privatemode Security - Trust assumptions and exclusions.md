---
type: "source"
kind: "webpage"
title: "Security | Privatemode"
author: ["Edgeless Systems"]
publisher: "Privatemode / Edgeless Systems"
link: "https://docs.privatemode.ai/security/"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security | Privatemode

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Privatemode Manifest - Change Visibility Versus Independent Approval.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Undated living Security documentation, read 2026-10-19 EDT.

**Who is behind it.** Commercial provider documents own architecture and guarantees; not independent assessment.

## Facts

- Threat model explicitly says default acceptance does not block provider changes. Exact excerpt: "The change isn't blocked." (Security / Trust assumptions / Reference values). As of Read2026-10-20UTC. Original source's own reported result or documented design; not independently replicated here. ^f1
- Hosted browser app additionally trusts Edgeless Systems and Cloudflare. Exact excerpt: "Edgeless Systems and Cloudflare" (Security / Trust assumptions / Web app). As of Read2026-10-20UTC. Original source's own reported result or documented design; not independently replicated here. ^f2

## Views

- Edgeless Systems describes verifiable confidentiality under explicit trust assumptions and exclusions. Default acceptance of new reference values remains provider-trusting, while pinning changes that relationship. ^v1

## Summary

The Security page describes the provider’s confidentiality model and the parties and components that remain trusted. It explicitly says that default acceptance of a provider-published manifest does not block the change, and that the hosted web application adds its code-delivery providers to the trusted base. Those statements distinguish checking agreement with selected reference values from independently approving the values or trusting client delivery. The page is commercial documentation, not an independent test. The import read its trust assumptions and exclusions without checking source builds, client distribution, live manifests or deployment behavior. No publication date is inferred. Its companion manifest page receives a separate note, preserving the identity and scope of each living document.

## Methods and limits

Read the complete Security page, particularly trust assumptions and exclusions. No client, deployment, code or independent audit was tested.

## Source and versions

- https://docs.privatemode.ai/security/
