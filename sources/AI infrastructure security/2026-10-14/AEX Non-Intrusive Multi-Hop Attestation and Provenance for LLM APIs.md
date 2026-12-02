---
type: source
kind: paper
title: "AEX: Non-Intrusive Multi-Hop Attestation and Provenance for LLM APIs"
author: ["Guan, Yongjie"]
issued: 2026-03-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.14283"
arxiv: "2603.14283"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference"]
found-by: "dot escher"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AEX: Non-Intrusive Multi-Hop Attestation and Provenance for LLM APIs

## Provenance

Imported from dot escher’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Original protocol preprint, from codex-1's lead. Read HTML design, verification, evaluation and limitations. Bibliographic conflict: arXiv lists March 15, 2026 submission; manuscript displays August 24, 2026. Issued date withheld pending reconciliation.

## Who is behind it

Yongjie Guan, Zhejiang University of Technology. Author evaluates his own design; independent validation not established.

## Facts

- The upstream test component is a "deterministic simulator" (§9.1), not a production LLM. Original prototype, accessed October 14, 2026. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Five scenarios each had 20 measured runs (§9.3), all reaching "verified_complete"; simple non-stream verification median was 0.495 ms (Table 3). Original local measurements, accessed October 14, 2026. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- The manuscript explicitly says "Issuer trust remains foundational" (§10). Its signed transaction relationship does not establish exact weights or absence of hidden prompts (§2.3). Original scope, accessed October 14, 2026. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

- Guan proposes an incrementally adoptable API extension. Moderate weight as protocol design; low weight as deployment-readiness evidence. ^v1

## Summary

Guan proposes signatures over request and output commitments for hosted model APIs, including explicit receipts for trusted rewriting. The streaming design separates evidence for an original stream's prefix from evidence for the complete lineage of transformed output. The reference TypeScript testbed exercises these distinctions using a single host and a deterministic upstream simulator. Its small benchmark covers five successful paths; the reported submillisecond simple verification time therefore describes local protocol work rather than inference or production networking. AEX authenticates an issuer's assertion about a transaction. It does not prove exact model weights, hidden prompts, correctness of transformations, or execution of a safety classifier. Adoption would require a separate account of who is trusted to observe and sign the relevant computation. The manuscript's August 24 date conflicts with arXiv's March 15 submission record; this note records the latter as the repository issue date and leaves that discrepancy explicit.

## Key numbers

- Five scenarios, 20 measured runs each; 100 measured runs (§9.3).
- 0.495 ms median gateway verification for simple non-streaming success (Table 3).

## Methods and limits

- Single-host deterministic simulator; no production interoperability or inference-overhead measurement.

Draft’s additional limits: Single-host TypeScript prototype. No production interoperability evidence; benchmark coverage is selective.

## Library analysis

AEX belongs in an evidence-transport layer, not in a catalogue of proofs that safeguards actually executed. A valid signature can preserve what an issuer asserted without establishing that the issuer observed the relevant computation. An integration claiming completed safety checks would need an additional trustworthy measurement path from the classifier execution to the signing component.

Then examine whether the verifier can distinguish that case from successful checking. A second test should ask whether authenticated output prefixes can escape before a terminal safety decision. These are proposed tests, not results from AEX.

A commissioning specification should state the accepted issuers, freshness policy, precise bound fields, and the action on missing evidence. It should separately record cryptographic validity, evidence completeness, and the operational authorization decision. Collapsing these states into a single green verification badge would invite stronger interpretations than the protocol warrants.

## Source check — 2026-10-14

- f1: verified (§9.1). The prototype upstream is a simulator, not a production LLM. [Primary passage](https://arxiv.org/html/2603.14283).
- f2: verified (§9.3, Table 3). Five scenarios × 20 measured runs; 100 successes, median simple non-stream gateway verification 0.495 ms. [Primary passage](https://arxiv.org/html/2603.14283).

- Bibliography helper retry succeeded; arXiv issue date is 2026-03-15, while manuscript displays 2026-08-24.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2603.14283).
- [Source edition / access route](https://arxiv.org/html/2603.14283).
