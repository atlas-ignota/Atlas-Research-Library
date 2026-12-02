---
type: source
kind: webpage
title: "Using Gemini API keys"
author: ["Google"]
publisher: "Google AI for Developers"
link: "https://ai.google.dev/gemini-api/docs/api-key?hl=en"
accessed: 2026-10-14
license: "CC BY 4.0; code samples Apache 2.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Using Gemini API keys

**Provenance.** Official documentation read to check whether a May 2026 key-deletion measurement can describe current Gemini credentials. Read the key-type, creation, security and leak-response sections; fetched the English page. Search-index text included an earlier September migration deadline that the currently opened English body did not contain; this note follows the fetched body.

**Who is behind it.** Google documents its own authentication and migration behavior. Its qualitative speed claims are not measured latency data.

## Facts

- Standard keys "don't identify a caller", whereas authorization keys are "Bound directly to a Google Cloud service account" (API key types: standard versus authorization). As of 2026-10-14 access; original provider description. ^f1
- New AI Studio keys became authorization keys starting "May 28, 2026" (same section). As of access; original provider statement. ^f2
- Gemini rejects unrestricted standard keys; "explicit restrictions applied continue to work" for standard keys (same section). As of access; original current English text, not independent validation of endpoint rollout. ^f3

## Views

- Google describes faster leaked-key enforcement for authorization keys, but supplies no numeric revocation deadline or measured distribution here. It recommends replacing a leaked key, updating applications, disabling/deleting the old key and auditing usage. ^v1
