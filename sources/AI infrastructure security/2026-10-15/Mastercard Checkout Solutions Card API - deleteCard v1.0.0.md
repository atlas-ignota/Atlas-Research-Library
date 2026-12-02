---
type: source
kind: webpage
title: "Mastercard Checkout Solutions Card API (OpenAPI specification v1.0.0)"
author: ["Mastercard"]
publisher: "Mastercard"
link: "https://static.developer.mastercard.com/content/mastercard-checkout-solutions/swagger/card_v1.yaml"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
license: "Apache 2.0"
status: unreviewed
standing: noncanonical
---

# Mastercard Checkout Solutions Card API

**Provenance.** Official OpenAPI YAML, fetched with `fetch-source`. Read header, server/path definitions, `deleteCard` parameters, successful response and session-affinity headers. File identifies Apache 2.0. Full licensed specification preserved as Mastercard Checkout Solutions Card API - Full text.

**Who is behind it.** Mastercard's general Checkout Solutions interface specification, not an independent test or an Agent Pay-specific credential contract.

## Facts
- `DELETE /cards/{cardId}`, against production base `https://api.mastercard.com/src/api/digital/payments`, deletes an enrolled card. Its `requestor` parameter identifies the "Entity initiating the card deletion." Values: CARDHOLDER, MERCHANT, ISSUER, WALLET (`deleteCard`). Original, as read 2026-10-15. ^f1
- Reasons include SUSPECTED_FRAUD, ACCOUNT_CLOSED, OTHER and DEFAULT. HTTP 200 is described as "Returned when the card and its dependencies has been successfully deleted." (`deleteCard.responses`). Original, as read 2026-10-15. ^f2
- Response headers guide subsequent calls to the same server for affinity; the specification warns that ignoring `X-Src-Cx-Flow-Id` may produce "site replication errors" (`deleteCard.responses.headers`). It states no deadline for revocation at every authorizer. Original, as read 2026-10-15. ^f3

## Views
- Lane assessment: requestor enums identify the recorded originator within an authenticated integration. They do not confer network-delete privileges on arbitrary cardholders or merchants. A successful deletion response is stronger evidence than a locally deleted record, but is not a measured propagation bound. ^v1

## Summary
This current general Card API provides a concrete network deletion operation, multiple initiator categories and explicit success semantics. Pair it with [[Manage Tokens - Mastercard network deletion versus local deletion]] for issuer coordination and required offboarding touchpoints. The API does not describe Agent Pay directory removal or its effect on previously issued agent tokens.

## Key numbers
- Version 1.0.0; HTTP 200 on successful deletion; four requestor values (header/`deleteCard`).

## Methods and limits
Selected relevant schemas read, not every enrollment field. No token-suspension API is established by this particular operation. Apache license applies to this file; it was not inferred for the separate MDES YAML.
