---
type: "source"
kind: "webpage"
title: "The manifest"
author: ["Edgeless Systems"]
publisher: "Privatemode / Edgeless Systems"
link: "https://docs.privatemode.ai/security/attestation/manifest/"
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

# The manifest

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Privatemode Manifest - Change Visibility Versus Independent Approval.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Living documentation, version selector1.59(latest); companion page Security. No publication date displayed.

**Who is behind it.** Commercial provider documents own architecture and guarantees; not independent assessment.

## Facts

- Default proxy accepts currently published manifest and records it; pinned mode refuses mismatch. Exact excerpt: "With a pinned manifest, the proxy refuses the deployment." (The manifest / opening and Change visibility). As of Read2026-10-20UTC; undated living page. Original source's own reported result or documented design; not independently replicated here. ^f1
- Default mode trusts the currently published manifest and records accepted manifests to an append-only local audit log. Exact excerpt: "records every manifest it accepts to an append-only local log" (Change visibility / Default mode). As of 2026-10-19 EDT, undated living documentation. Original provider documentation; no actual client behavior tested. ^f2

## Views

- Edgeless Systems presents manifests as an attestation trust anchor. Its documented default and pinned modes place different demands on prior approval of provider changes. ^v1

## Summary

This living documentation explains how the expected manifest is compared with the deployment enforced by the coordinator. The default mode adopts the provider’s published manifest and records acceptance locally; pinning instead refuses a mismatch. Change visibility and prior independent approval are therefore different properties. The page also describes policy hashes, hardware reference values and model-weight integrity, but these are provider architecture claims rather than independently tested behavior in this import. No release date is inferred from the copyright year or current version selector. The import read the page without checking a live production manifest, client logs, reproducible builds or actual refusal behavior. The companion Security page is recorded as a separate work so its broader trust assumptions are not conflated with this manifest description.

## Methods and limits

Read the complete manifest documentation. No source build, live manifest, client audit log or refusal behavior was independently tested. The broader Security page is indexed separately.

## Source and versions

- https://docs.privatemode.ai/security/attestation/manifest/
