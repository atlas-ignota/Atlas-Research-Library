---
type: source
kind: paper
title: "Beyond the Mandate: A Systematic Security Analysis of the Agent Payments Protocol (AP2)"
author: ["Aviv, Avital", "Gandh, Parth A.", "Bitton, Ron", "Shabtai, Asaf"]
issued: 2026-08-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.23858"
arxiv: "2608.23858"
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

# Beyond the Mandate: A Systematic Security Analysis of the Agent Payments Protocol (AP2)

**Provenance.** arXiv v1 (24 August 2026), fetched as a PDF. A reading sub-agent summarised the whole paper. I re-read the abstract, §1, §5.3–5.6 and §9 in the extracted text, and the quotes come from those sections. Found through a discovery search for AP2 attacks. The byline spells the second author "Gandh", as does `bib`; the full name may be Gandhi, but this is unverified.

**Who is behind it.** Security researchers at Ben-Gurion University of the Negev (Shabtai's group) and Intuit (Bitton). No funding or conflict statement appears. The authors built their own AP2 testbed and scanner and evaluate both themselves. No disclosure to Google is reported.

## Facts
- **Scope: AP2 v0.2.** The paper analyses AP2 v0.2, which "adds Human-Not-Present (HNP) flows for autonomous transactions and defenses against replay attacks" and was released in April 2026 (§1). "No complete public AP2 deployment was available", so the authors built a testbed spanning five deployment architectures (abstract; §9.2.1). Original, as of August 2026. ^f1
- **Catalogue and attacks.** "The resulting catalog contains 48 threats spanning five attack families", of which eight reach "the High band in at least one architecture". Five proof-of-concept demonstrations cover all eight (abstract). The demonstrations are qualitative; no success rates are given (sub-agent reading, consistent with §6 headings). ^f2
- **Signatures prove keys, not people.** "In all cases a valid signature proves only that the relevant key was used; it does not establish that the principal it identifies actually approved the action" (§5.3, Authority Spoofing). Original analysis. ^f3
- **Replay and fan-out.** One state-binding threat is "replaying a closed mandate or fanning out one open mandate across multiple executions" (T-31). Another is that "AP2 does not tie a receipt to the validity window of the mandate that authorized it, so a stale receipt can settle a lapsed authorization" (T-37) (§5.5). Original threat analysis. ^f4
- **Who the signatures name.** "AP2 binds signatures to platform identities, not to the tenants, sub-merchants, and evidence chains that actually shape and account for the transaction" (§5.6, Multi-Tenant Isolation). A single marketplace identity "can hide the sub-merchant or intermediary responsible" (T-43). Original. ^f5
- **Unsigned risk signals.** "In the AP2 reference implementation [8], the SA populates risk_data as a mutable field forwarded with the mandate, and no verifier checks its origin or integrity" (§6, AM5). A fraudster running its own shopping agent can therefore suppress step-up checks. Original testbed observation. ^f6
- **Scope limits.** "We exclude payment-network and issuer processing, which AP2 does not define or change" (§3.1). The proofs of concept "do not measure whether or how the resulting AP2-layer failures affect card networks, issuers, acquirers, or other payment-rail systems" (§9.2.1). ^f7

## Views
- Aviv and colleagues argue that "agentic authorization protocols should bind relevant pre-signature context to issued artifacts or reject execution paths that do not produce such bindings" (§9.1.1). Their reasoning is that the proofs of concept succeed "without forging signatures or breaking cryptographic checks" (§9.1.1). Moderate confidence: this rests on their own testbed. ^v1
- They say AP2's security "depends on its protocols and deployment architecture". AP2 mitigations "cannot retroactively secure the flawed protocol exchange that produced" a mandate (§9.1.2). ^v2

## Summary
The paper builds a MAESTRO-based threat model for AP2 v0.2: five lifecycle phases, five deployment architectures, four threat actors, eleven attack surfaces, eighteen capabilities and six goals. It catalogues 48 threats in five families:
- **F1, Semantic Manipulation;**
- **F2, Authority Spoofing;**
- **F3, Supply-Chain & Trust-Root Subversion;**
- **F4, State-Binding Failures;**
- **F5, Accountability Failures.**

The threats are scored with AIVSS per architecture. Eight are High, and five proof-of-concept chains demonstrate them on a custom testbed. The paper also offers a deployment-aware scanner, a comparison with STRIDE-GPT (66.7% of the catalogue covered fully or partially) and an eight-rater agreement study.

The key points are about principal binding and lifecycle.
1. A mandate ties spending to a key; whether a human principal approved it depends on unsigned context (discovery, tool calls, A2A messages, the consent surface).
2. Mandate signatures name platform-level identities, so the tenant or sub-merchant actually responsible can be hidden.
3. Replay and stale-receipt threats sit in the "state-binding" family. This shows that time limits on authority (`exp`) are not tied to settlement.

The paper does not discuss revocation of a mandate.

## Key numbers
- 48 threats; 8 High; 5 families with 10, 9, 13, 9 and 7 threats respectively (sub-agent reading, consistent with §5 family counts read for F2–F5).
- STRIDE-GPT coverage 32/48 = 66.7% (§8.1).
- Rater agreement: Gwet's AC2 = 0.984; 111 of 120 ratings (92.5%) matched the reference band (§8.2; sub-agent reading, not re-read).

## Methods and limits
- Testbed only; Google's public implementation "covers only part of the protocol" (§9.2.1).
- Severity scores are the authors' AIVSS assignments, checked by a small rater study.
- The test agents' LLMs are not stated (sub-agent reading).
- No disclosure or vendor response is reported.
