---
type: source
kind: paper
title: "A Formal Analysis of Agent Payment Protocols"
author: ["Jiang, Ke", "Yu, Mohan", "Chang, Yuan", "Jangid, Mohit Kumar", "Niu, Jianyu", "Wang, Cong", "Zhang, Yinqian"]
issued: 2026-08-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.00060"
arxiv: "2609.00060"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A Formal Analysis of Agent Payment Protocols

**Provenance.** arXiv v1 (30 August 2026), read from the PDF (`fetch-source`): main text, appendices A–B and Table VI. A discovery sub-agent found it by searching for security analyses of agent payment protocols. Full text: A Formal Analysis of Agent Payment Protocols - Full text.

**Who is behind it.** Security and formal-methods researchers. Most are at Southern University of Science and Technology (Zhang's group); the others are at IIT and City University of Hong Kong. A Cong Wang of City University of Hong Kong is also a co-author of the x402 papers by Ling et al. (2605.30998 and 2607.12575); this is probably the same person, but the identity is not confirmed. No funding statement appears. The authors model protocols they do not maintain. They report responsible disclosure to the protocol maintainers and withhold exploit details.

## Facts
- **Protocols modelled.** The paper models four protocols in Tamarin: x402, the Machine Payments Protocol (MPP), the Agentic Commerce Protocol (ACP) and AP2. Each model is pinned to a source revision. Across "86 verification cases", the analysis "reproduces 46 known or calibration cases and identifies 40 previously undocumented formal-consistency findings" (abstract). By protocol, the new findings are "13 in x402, 12 in MPP, 10 in AP2, and 5 in ACP" (§V-C). Original, as of August 2026 snapshots. ^f1
- **The agent is not trusted.** "We do not trust the agent to preserve the user's intended transaction context ... we ... ask whether the protocol remains secure when the agent issues protocol-valid actions that may deviate from the user's original intent" (§III-A). Original threat model. ^f2
- **Credential lifecycle and revocation.** The paper defines property P17 as: "Credential use and retry respect issuance, expiry, revocation, and recovery states" (Table II). In Table III, the P17 row lists a single x402 case (13). The extracted text of that table is garbled for the other protocols, so their P17 counts are not recorded here. Two of the known cases in Table VI carry P17: "An open mandate lacks verifier-side consume-once enforcement" (AP2, citing arXiv 2602.06345 and repository issues 45 and 118), and "A delegated token is not rebound to its complete allowance at transaction time" (ACP, repository issue 228 / PR 230). Original analysis plus repository evidence. ^f3
- **x402's sign-in extension.** For the Sign-In-With-X extension, "Nonce uniqueness is mandatory, whereas used-nonce tracking is only recommended" (Table VI, x402 known case). This repeats the official SIWX specification. ^f4
- **AP2 payee check falls back to display fields.** In the AP2 Python SDK, if a Merchant `id` is empty, `merchant_matches()` "falls back to the mutable display fields". A different merchant with the same name and website therefore satisfies `allowed_payees` (§VI-B, AP2-17). The authors call this an SDK witness, i.e. evidence from accepted SDK behaviour rather than a deployed exploit. ^f5
- **MPP double charge on retry.** "The Tempo session draft updates spent before returning the corresponding response." If that response is lost, a retry "can repeat the accounting step" (§VI-D, MPP-14). This is shown symbolically only, because the pinned mpp-go repository does not implement Tempo sessions. ^f6
- **ACP signatures optional.** "ACP's OpenAPI contracts require ordinary authentication ... but Signature and Timestamp are optional." A request can therefore be valid "without cryptographically binding its canonical body, method, path, actor, audience, and freshness" (§VI-A, ACP-18). Contract-level finding. ^f7
- **Reproduction across implementations.** x402 findings 01, 03, 05, 14 and 25 "are reproducible across all three implementations" (Coinbase, Thirdweb, x402-rs), which the authors take as "suggesting protocol-level rather than codebase-specific causes" (§VI-D; Table IV). Original. ^f8
- **Scope of the count.** The 40 findings are "limited to the analyzed snapshots and modeled trust boundaries; the count does not represent demonstrated vulnerabilities in production deployments" (§V-C). Original limitation. ^f9

## Views
- Jiang and colleagues conclude that "delegated authorization must remain consistent with its resulting economic and service effects across actors, states, and protocol stages" (abstract). They recommend that protocols "explicitly bind authorization, payment, settlement, and fulfillment across actors and stages" and treat retries and failures "as part of the security state machine" (§VII). Their reasoning comes from 40 counterexamples, each repaired in a minimally strengthened model that they verify. ^v1
- They caution that the results are "sound symbolic results for the encoded models, but not implementation, model, or property completeness" (§IV-E). ^v2

## Summary
This is the first common, machine-checked comparison of the four main agent payment protocols:
- **x402:** HTTP 402 with on-chain signed transfers.
- **MPP:** Tempo and Stripe's Challenge–Credential–Receipt HTTP authentication scheme, with method-specific settlement.
- **ACP:** OpenAI and Stripe's checkout protocol with delegated, allowance-bounded payment tokens.
- **AP2:** Google's signed Checkout and Payment Mandates.

The authors map every protocol onto eight abstract roles (user, agent, wallet, provider, facilitator, ledger, registry, observer) and a shared lifecycle. They check source-grounded properties and consolidate the counterexamples into 18 property families, P1–P18. For each finding they build a matched reference model that differs only in the missing guard and prove that it restores the property.

Three points matter most for how spending is tied to a principal and revoked.

First, the model's trust anchor is the wallet or trusted authorization component, which "is trusted only for the transaction terms it explicitly authenticates" (§III-A). None of the four protocols gives the verifier a responsible legal principal. Each gives a key or credential plus constraints.

Second, revocation and lifecycle (P17) appears in only a handful of cases in the readable parts of Tables III and VI. Most findings concern binding and duplicate effects. Lane interpretation: this fits the specification texts read in this run. They say little about withdrawing authority once it is granted, and what they do say (expiry, single use) depends on verifier-side state that is sometimes only recommended (^f3–^f4).

Third, the duplicate-effect findings (MPP-14 session spend, ACP-14 MCP idempotency, x402 duplicate settlement) show that per-session or per-allowance budgets can be overspent on retry or under concurrency. A cap that looks hard on paper can be soft in practice.

## Key numbers
- 86 verification cases; 46 known or calibration; 40 new (abstract; §V-C; ^f1).
- New findings by protocol: x402 13, MPP 12, AP2 10, ACP 5 (§V-C).
- By domain: 17 Integrity, 16 Payment, 7 Service (§V-C).
- 11,949 lines of Tamarin model code and 529 lemmas. A full run takes 99.68 s of wall-clock time (§V-A).
- Ten representative findings validated beyond the models: by implementation proof of concept, SDK/schema witness or source-aligned symbolic trace (§VI; Table V).

## Methods and limits
- **Symbolic models only.** They are Dolev–Yao models built from specifications. Implementation fidelity was tested for x402 only, against three codebases (Table IV).
- **Faithfulness.** Tamarin "cannot prove that our translation of prose, schemas, and code is faithful" (§IV-E).
- **Snapshots.** The specifications evolve quickly (AP2 v0.2, MPP drafts), so findings may already be fixed or obsolete.
- **Not covered.** Card networks' token lifecycle (Visa Intelligent Commerce, Mastercard Agent Pay) and identity or KYC of principals are outside the models.

## Other versions
None seen beyond v1. It cites [[Five Attacks on x402 Agentic Payment Protocol]] (as [16]), [[Free-Riding the Agentic Web - x402 security analysis]] (as [17]) and [[When HTTP 402 Meets the Blockchain - x402 facilitator risks]] (as [35]).
