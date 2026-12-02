---
type: source
kind: standard
title: "Tempo Session Intent for HTTP Payment Authentication (draft-tempo-session-00)"
author: ["Horne, L.", "Konstantopoulos, G.", "Robinson, D.", "Ryan, B.", "Moxey, J."]
issued: 2026-10-05
publisher: "Tempo Labs (Internet-Draft, paymentauth.org)"
link: "https://paymentauth.org/draft-tempo-session-00.html"
report-number: "draft-tempo-session-00"
accessed: 2026-10-15
license: "IETF Trust Legal Provisions (BCP 78)"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Tempo Session Intent for HTTP Payment Authentication

**Provenance.** This Internet-Draft (Informational, published 5 October 2026) defines MPP's streaming "session" intent on the Tempo chain. A sub-agent found it from paymentauth.org; I fetched it with `fetch-source` and read the abstract and §6.3–6.4 (channel lifecycle and contract functions).

**Who is behind it.** All five authors are from Tempo Labs, which operates the chain and the escrow contracts the draft specifies. This is vendor specification text.

## Facts
- **What the session intent is.** It specifies "unidirectional streaming payment channels for incremental, voucher-based payments suitable for low-cost metered services" (Abstract). Original, as of 5 October 2026. ^f1
- **Channels never expire.** "Channels have no expiry—they remain open until explicitly closed" (§6.3). ^f2
- **Delegated signer.** `open()` takes an `authorizedSigner`, described as "Delegated signer; use 0x0 to default to payer" (§6.4.1). The payee settles with vouchers signed by the authorized signer, using cumulative amounts (§6.4.2). ^f3
- **Forced close takes at least 15 minutes.** A payer-side stop is a forced close: "User requests channel closure, starting a grace period of at least 15 minutes", after which the user calls `withdraw()`. The grace period "allows the payee time to submit any outstanding vouchers before forced closure" (§6.4.5). If the payer tops up the channel, any pending close request is cancelled (§6.4.3). ^f4

## Views
- None stated beyond the design rationale in ^f4: the grace period protects the payee.
