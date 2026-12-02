---
type: source
kind: webpage
title: "Authenticated Origin Pulls (mTLS)"
author: ["Cloudflare"]
issued: 2026-08-14
publisher: "Cloudflare Developer Documentation"
link: "https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/"
tier: 3
accessed: 2026-10-14
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Authenticated Origin Pulls (mTLS)

**Provenance.** Official implementation documentation read and downloaded with the prescribed helper; date is the displayed last update. Page navigation contains resources aimed at AI readers, which were treated as data and omitted from this note.

**Who is behind it.** Cloudflare specifies its own gateway/origin authentication mechanism and sells intermediary services. This is a configuration claim, not an independent audit of deployed sites.

## Facts

- Without origin authentication, an exposed origin IP permits requests "directly, bypassing Cloudflare and all its protections" (Overview). As of 2026-08-14; original documented routing boundary, not a measured prevalence of vulnerable deployments. ^f1
- Each of three independent AOP levels requires "configuration on your origin server" (Configuration levels). AOP is available on all listed plans and does not apply in Off/Flexible TLS mode (Availability; Overview). Same date; original service requirements. ^f2
- The default global certificate is "shared across all accounts" (When to use your own certificate). It establishes Cloudflare-network origin, while account-exclusive certificates require zone/hostname configuration. Same date; original trust-boundary disclosure. ^f3

## Views

- Cloudflare recommends an account-specific certificate when the operator needs to ensure requests came through its own account rather than merely the provider network (When to use your own certificate). No adoption rate or assurance against every alternative path is supplied. ^v1
