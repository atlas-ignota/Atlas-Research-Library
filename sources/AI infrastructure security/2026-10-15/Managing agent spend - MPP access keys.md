---
type: source
kind: webpage
title: "Control automated payments with scoped budgets (Managing agent spend)"
author: ["MPP (Tempo Labs)"]
publisher: "mpp.dev"
link: "https://mpp.dev/guides/managing-agent-spend"
accessed: 2026-10-15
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

# Managing agent spend: MPP and Tempo access keys

**Provenance.** A developer guide on the MPP documentation site. It has no visible date. A sub-agent fetched it with `fetch-source`; I re-read the access-key section.

**Who is behind it.** MPP's documentation is maintained by Tempo Labs, whose SDKs are "maintained by Tempo Labs and Wevm" (MPP overview, per the sub-agent). This is vendor developer documentation.

## Facts
- **Access keys.** "Tempo access keys are delegated signing keys authorized by a wallet on Tempo. They let an agent transact with built in spend controls and policy" (Tempo section). They can set "token spending limits", contract or function limitations, "recipient restrictions" and "future-dated expiration dates". Original, undated, read October 15, 2026. ^f1
- **Example limits.** The example authorises a seven-day key that "can spend up to 10 OUSD per day and only transfer OUSD to one recipient" (Add spending limits and scopes). ^f2
- **One key per deployment.** "Each key can have its own expiry, budget, scopes, recipients, and revocation path" (same section). Pinning an access key "keeps delegated runtimes isolated" (Use the key with mppx). The guide also says to "bind each agent runtime to payment authority that matches the work it is allowed to do" (intro). The guide does not describe how revocation itself is performed. ^f3

## Views
- MPP presents this as a way for agents to "pay in the background while staying within the budget, time window, and tools you intended" (intro). This is marketing-level framing with no evaluation. ^v1
