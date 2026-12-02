---
type: source
kind: article
title: "8 eMudhra certificates are compromised. Here's what you need to know"
author: ["Patton, Christopher", "Westerbaan, Bas", "Trishna", "Hartman, Jeremy"]
issued: 2026-10-20
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/emudhra-certificate-compromise/"
accessed: 2026-10-21
tier: 2
areas: ["Cyber and infrastructure resilience", "AI infrastructure security"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 8 eMudhra certificates are compromised. Here's what you need to know

**Provenance.** Late-arriving dot draft; checked primary article and both tables. Metadata from page; no DOI/arXiv identifier found.

**Who is behind it.** Cloudflare responders describe their own services; operational access and commercial interest. Independent verification unchecked.

## Facts

- Cloudflare reports eight compromised intermediates; awareness October 19, 2026, approximately "17:00 UTC" (opening; timeline). As of October 20; original responder account. ^f1
- Its review had "not identified active exploitation" on Cloudflare services (opening). As of October 20, 2026; original scoped self-report. ^f2
- Client/WARP updates: October 20, 2026, "02:00 UTC"; One Agent iOS review pending (timeline). Original responder account. ^f3
- Tunnel update: October 20, 2026, "09:15 UTC" (timeline). Original responder account. ^f4
- CDN/server-side Zero Trust mitigations fully deployed: October 20, 2026, "19:20 UTC" (timeline). Original responder account. ^f5
- Further remediation had "much work still to be done" (Our response). As of October 20, 2026; original responder account. ^f6

## Views

- Authors recommend validating each application's actual TLS path; browser checks cannot establish another verifier's protection (Developer guidance). ^v1

## Summary

The account distinguishes centrally deployed mitigations from customer trust stores, dependencies and image restarts. SDK updates alone may leave certificate verification unchanged.

## Key numbers

- Eight intermediates; separate milestones in f1-f5.

## Methods and limits

- Vendor account; no package inspection, revocation test or global exploitation verification.
