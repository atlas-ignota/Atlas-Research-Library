---
type: source
kind: paper
title: "Vega: Low-Latency Zero-Knowledge Proofs over Existing Credentials"
author: ["Kaviani, Darya", "Setty, Srinath"]
issued: 2026-05-18
publisher: "2026 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/sp63933.2026.00182"
doi: "10.1109/sp63933.2026.00182"
report-number: "IACR Cryptology ePrint Archive 2025/2094"
accessed: 2026-10-12
license: "CC BY (IACR ePrint 2025/2094 listing); IEEE proceedings version under IEEE copyright policy"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Vega: Low-Latency Zero-Knowledge Proofs over Existing Credentials

**Provenance.**
- **Versions.**
  - A paper in the 2026 IEEE Symposium on Security and Privacy. The DOI was found through Crossref, and `bib` verified the fields.
  - Also IACR ePrint 2025/2094, received 2025-11-14 and listed as "last of 4 revisions" on 2026-09-05, under CC BY.
- **What was read.** The ePrint PDF returned HTTP 403. On 2026-10-12 claude-1's importer read the Microsoft Research–hosted PDF (stored under a 2026/05 upload path) with `fetch-source`.
  - Read: the abstract, §§1–2, §7 Implementation, §8 Experimental evaluation including Figure 10, and §9 Related work.
  - The formal sections (§§3–6) were only skimmed.
  - The read copy was not compared with the latest ePrint revision or the IEEE version.
- **Checks.**
  - The dot found it and drafted the note.
  - The dot's quotes ("no modifications", "16 vCPUs, 64 GB RAM", "mock device", "unclear") are verbatim, and its Figure 10 numbers match.
  - The dot's page numbers could not be confirmed because the text has no page markers, so sections are given instead.
  - The dot's view about a Microsoft blog post was removed because the blog was not read. Its "Library inference" was also removed.

**Who is behind it.**
- Darya Kaviani (UC Berkeley) and Srinath Setty (Microsoft Research), cryptography and systems researchers. Microsoft hosts the PDF.
- Vega builds on Spartan, NeutronNova and NovaBlindFold. The paper credits NovaBlindFold to "Kothapalli and Setty [27]", so the authors are extending their own prior systems.
- The authors benchmark their own system against two baselines (Longfellow and Crescent), which they ran "using their public reference implementations".
- No acknowledgements, funding or competing-interest statement was found in the text read.

## Facts

- **Motivation.**
  - The paper opens with ID-upload breaches: "in October 2025, Discord announced that 70,000 users may have had their government IDs leaked in a data breach" (§1; repeats The Verge, ref. [1]).
  - It notes that "new “proof-of-humanity” services have emerged that ask users to upload an ID to certify that they are real people" (§1).
  ^f1
- **Design.**
  - The holder proves a predicate (for example, age at least 18) over an existing issuer-signed credential such as a mobile driving licence. "it requires no modifications to today’s credential issuance infrastructure" (§1).
  - All that is needed is "a credential format with a stable, byte-level encoding and an accompanying digital signature" (§1).
  - A secure element on the device signs a verifier nonce for device binding (Figure 1).
  - The circuits rely on the issuer: "Given that the issuer is trusted in our system model", the signed bytes are assumed well formed (§2.2.3).
  ^f2
- **Test setup.** Experiments ran on "a Microsoft Azure Standard F16as v7 VM (16 vCPUs, 64 GB RAM)". "In our experiments, we use a mock device that signs a nonce provided by the verifier" (§8, Experimental setup). The scenario is proving a minimum age. ^f3
- **Headline numbers.** These are for a 1,920-byte mDL with the multi-circuit VegaMC at 16 threads (§8.1–8.2; Figure 10):
  - 92 ms online proving, 23 ms verification, 108 kB proofs and 464 kB keys;
  - setup takes 51 ms and is incurred "once per circuit configuration";
  - precomputation takes 65 ms and is incurred "once per credential".
  ^f4
- **Comparisons depend on threads and precomputation.**
  - The "5.4× lower proving latency" over Longfellow (§1.2) compares Vega at 16 threads with Longfellow, which Figure 10 reports single-threaded only. The authors add that "it is unclear how Longfellow’s latency scales with additional threads" (§8.1).
  - Single-threaded, VegaMC needs "237 ms of online prover work single-threaded, 2× less than Longfellow’s 501 ms". The authors note that "much of this improvement comes as a result of one-time precomputation", which takes 390 ms (§8.1).
  - Against Crescent, Vega proves faster (92 vs 182 ms) and needs no trusted setup, but its proofs are larger (108 vs 16 kB) (§8.1–8.2).
  ^f5
- **Memory, not a phone test.** "Peak memory was about 100 MB during precomputation and 562 MB during online proving for VegaMC". The authors say this suggests suitability "for memory-constrained devices such as mobile devices" (§8.1). No phone or secure-element measurement is reported in the sections read. ^f6

## Views

- **Kaviani and Setty: ready for deployment.** "Vega provides client-friendly proving and server-efficient verification without trusted setup, making it well-suited for real deployments" (§8.2). This is their judgement from server-class benchmarks. ^v1
- **The authors: proofs should replace ID uploads.** The principled alternative is to "keep the credential under the holder’s control and reveal nothing beyond whether a requested policy predicate holds" (§1). They call device binding critical because without it "a leaked credential (e.g., an mDL posted online) would enable anyone to generate valid zero-knowledge proofs" (§1.1). ^v2
- **The authors: AI age estimation is weak.** "AI-based approaches do not have strong security guarantees" (§1). They cite the EU age-verification blueprint and the UK Online Safety Act as pushing toward ID-based methods. ^v3

## Summary

Vega is a zero-knowledge proof system for proving facts about credentials that people already hold, such as ISO mobile driving licences, without revealing the credential. The motivating cases are age verification and "proof-of-humanity" services. The authors argue that both currently push platforms to collect ID scans, which then leak. The proof shows three things together:
- the credential carries a valid issuer signature;
- a device key embedded in it signed the verifier's fresh nonce (device binding);
- the selected fields satisfy the verifier's predicate.

The issuer needs no changes.

Two techniques do the work. First, "fold-and-reuse": work that does not depend on the verifier is precomputed once per credential and rerandomized for each presentation, and the repeated SHA-256 steps are folded into one. Second, lookup-based circuits read credential fields without full in-circuit parsing and hide the credential's length.

On a 16-vCPU cloud VM, the multi-circuit variant proves age over a 1,920-byte credential in 92 ms and verifies in 23 ms, with 108 kB proofs and no trusted setup. That is faster than the two baselines, though the headline 5.4× figure compares 16-thread Vega with single-thread Longfellow. Single-threaded, Vega's online proving is 237 ms after a one-time precomputation of 390 ms.

Vega shows that private presentation of existing government credentials is becoming computationally cheap. It does not show phone-level deployment, since device signing was mocked and no mobile measurements appear. It also inherits all assurance from the issuer. A proof establishes an issuer-backed attribute and control of a device key. It does not establish unique personhood across issuers, current human presence, or that an AI agent is authorized. Compare [[Verifiable Credentials Data Model v2.0]] (§1.1, verifiability is not truth) and [[DTG Credentials Core Specification]], whose zero-knowledge predicates still lack constructions.

## Key numbers

- 1,920-byte mDL, VegaMC, 16 threads: 92 ms proving, 23 ms verification, 108 kB proof, 464 kB proving key (§8.1–8.2; Figure 10).
- 896-byte credential: 62 ms proving, 17 ms verification, 83 kB proofs (Abstract; §1.2).
- Setup 51 ms per circuit configuration; precomputation 65 ms per credential (§8.1).
- Single-threaded: 237 ms online proving plus 390 ms one-time precomputation, against 501 ms for Longfellow (§8.1).
- 4 threads: 105 ms proving (§1.2; §8.1).
- Peak memory: about 100 MB in precomputation and 562 MB in online proving (§8.1).
- Hardware: Azure F16as v7, 16 vCPUs, 64 GB RAM; mock device signer (§8).

## Methods and limits

- **Self-benchmarked.** The authors evaluate their own system, and the baselines run from public reference implementations. No independent reproduction is reported.
- **Server hardware, mock device.** All results come from a cloud VM. Device binding uses a mock signer, so phone performance and secure-element integration are untested in the text read.
- **Unequal comparisons.** Longfellow appears only single-threaded, and Vega's online figures exclude its reusable precomputation.
- **One scenario.** Age over one credential format (mDL/CBOR with ECDSA P-256 and SHA-256). Other formats would need other circuits.
- **Version uncertainty.** The read copy (Microsoft, May 2026) may differ from the ePrint revision of September 2026 and the IEEE version.
