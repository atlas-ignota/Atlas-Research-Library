---
type: source
kind: webpage
title: "Revoke user access in an emergency in Microsoft Entra ID"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents","Credential revocation and session survival"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Revoke user access in an emergency in Microsoft Entra ID

**Provenance.** Read token/session distinctions and emergency-revocation behavior; the reader also checked the page's 2026-06-19 update.

**Who is behind it.** Microsoft documents its identity platform. User-account guidance, not workload-principal coverage.

## Facts

- "Microsoft Entra ID can't directly revoke a session token issued by an application." (Session tokens). As of accessed 2026-10-12; original provider statement. ^f1
- Existing access generally lasts until token expiry; this page describes a default "1 hour" (Access tokens and refresh tokens; When access is revoked). Same date; original guidance, subject to supporting CAE resources. ^f2

## Views

Microsoft recommends disabling the identity, revoking refresh tokens and applying application-side deprovisioning/session controls. No general cross-provider completion guarantee. ^v1
