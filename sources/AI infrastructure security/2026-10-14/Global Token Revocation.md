---
type: "source"
kind: "standard"
title: "Global Token Revocation"
author: ["Parecki, Aaron"]
issued: "2026-02-25"
publisher: "IETF Internet-Draft archive"
link: "https://www.ietf.org/archive/id/draft-parecki-oauth-global-token-revocation-06.html"
license: "IETF Trust Legal Provisions / BCP 78"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Global Token Revocation

## Provenance

Imported from `dot escher 2026-10-14/Global Token Revocation - Optional completion notification in an expired draft.md`. Two quoted fact blocks were checked against [Internet-Draft revision 06, published 2026-02-25; expired 2026-08-29](https://www.ietf.org/archive/id/draft-parecki-oauth-global-token-revocation-06.html). The importer read the cited passages.

## Who is behind it

Aaron Parecki lists Okta affiliation. Identity-engineering proposal with implementer interests; the inspected document is an expired individual Internet-Draft, not an endorsed IETF standard.

## Facts

- HTTP 204 indicates token revocation "has begun", rather than completed (§3.4.1). Original proposed interface semantics in revision 06, published 2026-02-25. ^f1

- Access-token revocation is "optional" and is not required for a success response (§4). Refresh-token revocation and reauthentication are required separately (§3.3). Original draft requirements as of 2026-02-25. ^f2

## Views

Parecki recommends narrow credential scopes and separate credentials per integration (§7.3), reasoning that a malicious receiver should not replay authorization across systems. These are proposed security conditions, without measured deployment effectiveness or a stated numerical confidence. ^v1
