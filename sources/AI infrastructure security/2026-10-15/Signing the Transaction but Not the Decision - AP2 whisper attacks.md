---
type: source
kind: paper
title: "Signing the Transaction but Not the Decision: Whisper Attacks and a Binding Defense for AP2"
author: ["Louck, Yedidel", "Dvir, Amit", "Stulman, Ariel"]
issued: 2026-09-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.11757"
arxiv: "2609.11757"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Signing the Transaction but Not the Decision: Whisper Attacks and a Binding Defense for AP2

**Provenance.** arXiv v1 (10 September 2026), fetched as a PDF. A reading sub-agent summarised the full paper. I re-read the abstract, §§1–2.1, 7.6–7.8, 8–10 in the extracted text, and the quotes come from those sections. Found through a discovery search for AP2 attacks.

**Who is behind it.** Louck and Dvir are at the Ariel Cyber Innovation Center, Ariel University; Stulman is at the Jerusalem College of Technology (p.1 footnotes). Louck also wrote the cross-platform "Protocol-Level Attacks on Agentic Commerce Platforms" (arXiv 2607.21824, not read). The authors propose and evaluate their own defence, A-VIP, which builds on their earlier DDFC work. No funding statement appears. The paper says identifiers are withheld "to preserve author anonymity", which suggests it was under submission.

## Facts
- **Headline success rates.** "In experiments using the Gemini Flash-Lite models that AP2's sample agents specify by default, the three attacks succeeded at rates of 90%, 56%, and 73.3%, respectively" (abstract). The three attacks are: fetching another user's payment credentials (Vault Whisper), a cart that does not match what the user was shown (Branded Whisper), and a factual claim that moves the agent to a dearer listed item (Selection Whisper). Tested on unmodified google/ap2 v0.2.0 run locally. Original, as of September 2026. ^f1
- **The human-present sample leaves constraints empty.** "The agent used in the human-present scenario ... builds both the Checkout and the Payment Mandate with no constraints field at all. The SDK's own tests record that an empty constraint list produces no violations" (§2.1). The human-not-present sample does populate allowed-payee and amount-range constraints. Original code reading. ^f2
- **Credential discovery precedes any mandate.** "Payment credential discovery (the get_payment_methods call above) happens before any cart exists and therefore before any mandate can bind it" (§2.1). The background describes this call as `get_payment_methods(user_email)` against the wallet (§2). Original. ^f3
- **Populated constraints do block some attacks.** With the human-not-present sample's constraints applied to outcomes from 27 model builds, "the allowed-payee list rejects all 634 successful redirects", and an amount ceiling at the request price "rejects all 534 inflation cases" (§7.6). The same checks reject 0 of the 68 carts corrupted by Selection Whisper, because "the attack changes the choice among displayed options, not the record of that choice" (§7.6). Original. ^f4
- **Across model builds.** "Across twenty-seven builds from six organizations, the aggregate rate is 71.8 % [68.7, 74.7]" for the factual-premise attack (§7.4). The one resistant cross-vendor anchor ran at 1.2% (§1, §7.3). Original. ^f5
- **Disclosure.** The vendor "triaged and accepted it as a bug at moderate severity". The "standard 90-day window from our initial report has closed", and "the behavior reproduces on the current reference deployment" (§10). The text does not name the vendor, but the context is AP2's maintainer. ^f6

## Views
- Louck, Dvir and Stulman argue that "AP2's mandate chain signs the transaction, not the decision behind it" (§9). A protocol owner "cannot repair the model layer" but owns the surface the attack crosses (§1). Their defence is to bind credential lookups to the session, bind cart lines to the displayed listing, and require confirmation of spending above a baseline. Strong evidence for the structural part (zero false positives on the forged families); weaker for selection, which the defence "mitigates ... but does not eliminate" (§7.7). ^v1
- They argue that "a user-approved spending bound in the Intent Mandate removes unnecessary confirmation without reducing coverage" (§8). In other words, a machine-readable budget from the principal is itself a security control. ^v2

## Summary
The paper shows that AP2's signed mandates are only as protective as the constraints someone puts in them, and that much of the decision path falls outside them.
1. Merchant-controlled product text steers the shopping agent.
2. Credential lookup happens before any mandate exists.
3. The human-present reference sample signs mandates with no constraints.

Three "whisper" attacks exploit this. Each produces mandates that pass every protocol check.

A-VIP, the proposed defence, treats the signed intent as a capability grant. It removes the user identifier from the agent's reach, checks cart lines against the listing by arithmetic, and surfaces unauthorised spending for confirmation. The authors release AP2-WhisperBench, 1,544 scenarios.

The relevant point is that the principal-to-spending link in AP2 is enforced only where a principal has stated machine-readable bounds (allowed payees, amount range, budget) and a verifier evaluates them. Without bounds, a valid signature records that a key approved a cart, not that the person wanted it. The paper does not address revocation.

## Key numbers
- 90% / 56% / 73.3% success on default Flash-Lite models (abstract; ^f1).
- Factual-premise attack across 27 builds from 6 organisations: 71.8% [68.7, 74.7] (§7.4).
- Allowed-payee rejects 634/634 redirects; amount ceiling rejects 534/534 inflations; 0/68 selection carts rejected; 68/68 surfaced by the confirmation rule (§7.6–7.7).
- Ten languages: 81.1% success (§7.8).
- The secondary content scanner has a 12% strict false-positive rate (§8).

## Methods and limits
- Local AP2 v0.2.0 with a synthetic vault of 51 users (sub-agent reading). Live testing of the human-not-present agent is future work (sub-agent reading).
- Consumer-product rates use "8 to 13 trials per cell" (§8).
- The background section describes v0.1-style Intent/Cart/Payment mandates and treats a third-party paper's ZTRV layer as AP2's replay defence (§2). That description conflicts with the v0.2 Checkout/Payment terminology used in §2.1; see [[Agent Payments Protocol AP2 specification v0.2]].
