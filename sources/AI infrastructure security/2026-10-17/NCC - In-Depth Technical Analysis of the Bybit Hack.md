---
type: source
kind: post
title: "In-Depth Technical Analysis of the Bybit Hack"
author: ["Rivas, Mario","Santos, Ruben","Sanz, Jorge"]
issued: 2025-03-10
publisher: "NCC Group"
link: "https://www.nccgroup.com/research/in-depth-technical-analysis-of-the-bybit-hack/"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# In-Depth Technical Analysis of the Bybit Hack

**Provenance.** Independent public technical reconstruction by NCC Group researchers; found through citations in the Bybit investigation literature. Read the current original article in full, including code, signing-flow explanation and on-chain reconstruction. Author list/date from its byline. The old /research-blog/ route redirects to the canonical link above.

**Who is behind it.** NCC Group sells security consulting, including wallet and approval-process assessments advertised at the end of this article. This is original technical analysis of public code, APIs and chain activity, supplemented by other investigators’ findings; the authors do not claim access to the compromised developer’s complete forensic image.

## Facts

- Bybit required "at least three signers" (Introduction). As of March 10, 2025; NCC reconstruction. This source establishes the signing threshold, not the total owner count and not theft of three private keys. ^f1
- The malicious client signs altered data, then "replaces the resulting object with the original transaction data (keeping the tampered signature)" (The tampered JavaScript file). As of March 10; original code analysis. This explains why multiple people could each approve an unintended operation through one shared interface. ^f2
- NCC reports a live verification result: "the current version deployed in safe-client.safe.global does not accept a tampered proposal without a matching hash and signature" (Saving the tampered data into Safe{Wallet} APIs). As of March 10; original current-API test. This is a postincident behavior check; the article infers the earlier gateway gap rather than producing a complete historical server log. ^f3
- On chain, "The masterCopy contract reviewed that the signatures were correct for its parameters" (The Exploit). The approved delegated call replaced the proxy’s implementation pointer with attacker code. As of March 10; original transaction/bytecode reconstruction. Cryptographic validity did not establish informed authorization. ^f4
- Once enough signatures were collected, the transaction could be sent "by any address" (Saving the tampered data). As of March 10; original architecture analysis. NCC says the attacker submitted the transaction directly; signature collection and transaction submission were distinct privileges. ^f5

## Views

- NCC argues Bybit used a wallet "with a much larger attack surface than necessary" (Conclusion). It recommends narrowing contract functionality and improving human-readable interpretation of nested calls; this is design judgment, not a measured counterfactual prevention test. ^v1
- NCC says an internal service checking transactions against policy "may have prevented this attack" (Conclusion). It also gives conditional support to JavaScript pinning and hardware display checks. Each depends on exactly which delivery and verification components remain trustworthy. ^v2

## Summary

The article joins the off-chain user-interface manipulation to the valid on-chain operation that surrendered control of the wallet. Malicious JavaScript selectively substituted fields just before signing, collected signatures on the altered message and restored the ordinary-looking data object for orchestration. A delegated call then wrote a new implementation address into the proxy’s storage. The smart contract checked signatures correctly for the parameters it actually received; the humans had misunderstood the operation their signatures authorized.

NCC examines the gateway’s handling of proposed transactions and reports that a new version rejects mismatched hashes and signatures. This provides a concrete postincident control observation, though not a full historical reconstruction of the old service. It distinguishes the ability to collect signatures from the ability to submit the final transaction: any address could submit sufficient valid signatures. It also shows why an ordinary typed-data display can still fail when nested contract actions remain hard to interpret.

The article’s loss figures are contextual rather than the basis of the custody analysis. Its important number is a threshold of at least three signers; it does not establish the denominator of owners. Its recommendations concern constraining authorized operations, independent policy checks and understandable signing data, rather than a mathematical break of multisignature cryptography.

## Key numbers

- At least three signers (Introduction); three signatures collected in the described orchestration (Saving the tampered data).
- The exploit used delegated execution, operation value 1 (The Exploit); this is a transaction enum, not a key count.

## Methods and limits

Public malicious JavaScript, API behavior, transaction decoding and bytecode reconstruction. Example MetaMask/Trezor displays are reconstructions, not captured screens from the actual Bybit signing event. Early developer-intrusion details are repeated from other forensic reports. No exact theft-detection time or stolen-key count established here.
