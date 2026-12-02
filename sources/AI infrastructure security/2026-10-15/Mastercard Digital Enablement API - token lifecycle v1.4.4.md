---
type: source
kind: webpage
title: "Mastercard Digital Enablement API (OpenAPI specification v1.4.4)"
author: ["Mastercard"]
publisher: "Mastercard"
link: "https://static.developer.mastercard.com/content/mdes-digital-enablement/swagger/mdes-digital-enablement-api.yaml"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mastercard Digital Enablement API: token lifecycle

**Provenance.** Official OpenAPI YAML fetched with `fetch-source`; root read the header, suspend/unsuspend/delete operations, request schemas and lifecycle response schemas after a Mastercard reading agent located them. No issued date or license stated in this file.

**Who is behind it.** Mastercard's normative interface description for token-requestor MDES integration; no independent enforcement experiment.

## Facts
- Authenticated token requestors initiate lifecycle APIs. `POST /digitization/static/1/0/suspend`, `/unsuspend` and `/delete` accept up to ten tokens each. MDES coordinates changes and notifications: "The API is limited to 10 Tokens per request." (paths). Original, as read 2026-10-15. ^f1
- Suspend/delete `causedBy` labels are CARDHOLDER or TOKEN_REQUESTOR. Lifecycle `suspendedBy` additionally includes ISSUER and MOBILE_PIN_LOCKED. Response states include "Token is suspended and unable to transact" and permanent DEACTIVATED (`token_for_LCM`). Original, as read 2026-10-15. ^f2
- Responses report "State of each Token following this operation" (`SuspendResults`/`DeleteResults`) and a last-update `statusTimestamp`. These fields record state, not a multi-party propagation bound. Original, as read 2026-10-15. ^f3

## Views
- Lane inference: use per-token results and timestamps to audit the requested change; separately measure last accepted authorization. Initiator labels are not public unauthenticated access rights. ^v1

## Summary
MDES provides reversible suspension and permanent deactivation. The requestor-facing schema distinguishes who requested an action from who suspended a token. It describes no revocation SLA or retroactive cancellation of authorizations.

## Key numbers
- Ten tokens per lifecycle request; API version 1.4.4 (header/paths).

## Methods and limits
General MDES specification. Direct Agent Pay access to these exact operations and treatment of in-flight payments remain unverified.
