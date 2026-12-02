---
type: "source"
kind: "webpage"
title: "Preserve Content Credentials"
author: ["Cloudflare"]
issued: "2026-05-26"
publisher: "Cloudflare Developer Docs"
link: "https://developers.cloudflare.com/images/optimization/transformations/preserve-content-credentials/"
accessed: "2026-10-18"
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Preserve Content Credentials

**Provenance.** Official transformation-service documentation, read from fetch-source cache 3ae9b8b9091fcf17.txt. Canonical URL follows a redirect from /images/transform-images/preserve-content-credentials/. Displayed last-update date used.

**Who is behind it.** Cloudflare documents its own CDN/image-transformation behavior. Primary configuration semantics, without independent performance or adoption data.

## Facts

- For enabled preservation, Cloudflare says it will retain embedded credentials and "automatically append and cryptographically sign additional actions" (Enable). As of 2026-05-26 update; original service behavior description. ^f1
- When preservation is disabled, "any existing Content Credentials will always be discarded" (Enable). Same as-of; original explicit stripping rule. The page does not say which state is the global default. ^f2

## Views

- Cloudflare's instructions show how a transformation pipeline can preserve provenance by adding a signed step. They support a configurable path, not the inference that all Cloudflare-hosted images preserve credentials or that stripping is inevitable for every re-encode. ^v1
