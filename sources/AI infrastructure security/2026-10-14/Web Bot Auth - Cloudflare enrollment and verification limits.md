---
type: source
kind: webpage
title: "Web Bot Auth"
author: ["Cloudflare"]
issued: 2026-10-08
publisher: "Cloudflare Developer Documentation"
link: "https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/"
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

# Web Bot Auth

**Provenance.** Current official integration guide downloaded and read, including registration, required components, transitive trust and limitations. Date is the displayed last update. The web rendering contains AI-directed documentation-index boilerplate, omitted here.

**Who is behind it.** Cloudflare documents its own implementation of emerging HTTP-signature drafts. Platform-specific registration and verification are distinct from the general protocol; no real-world coverage or exclusion rates are given.

## Facts

- A bot must "register your bot and its key directory" and host its key directory over HTTPS before verified requests can be sent (§§2–3). As of 2026-10-08; original onboarding requirement. ^f1
- The implementation has "no nonce validation" (§4.3); it recommends short expiry rather than a seen-nonce database. Same date; original replay-boundary disclosure. ^f2
- Valid signatures can fail when they use unsupported components or parameter formats; the example endpoint can return 401 when the "key is unknown" (§4.4; Limitations). Same date; original technical acceptance rules, not a count of actual rejected legitimate requests. ^f3
- Trusted-intermediary identity propagation is "experimental and may change" (Transitive trust and the Forwarded header). Same date; original deployment caveat. ^f4

## Views

- Cloudflare recommends short signature expiry and specifies enrollment plus compatible syntax. An accountable gateway would additionally need principal/delegation checks and mandatory destination policy; those are this lane's inference, not this guide's demonstrated assurance. ^v1
