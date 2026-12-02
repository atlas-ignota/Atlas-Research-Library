---
type: source
kind: paper
title: "Zero-Knowledge Proofs of Training for Deep Neural Networks"
author: ["Abbaszadeh, Kasra", "Pappas, Christodoulos", "Katz, Jonathan", "Papadopoulos, Dimitrios"]
issued: 2024-12-02
publisher: "Proceedings of the 2024 on ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3658644.3670316"
doi: "10.1145/3658644.3670316"
report-number: "2024/162"
accessed: 2026-10-13
license: "http://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
oa-url: "https://doi.org/10.1145/3658644.3670316"
oa-version: "publishedVersion"
---

# Zero-Knowledge Proofs of Training for Deep Neural Networks

**Provenance.** Read primary ePrint abstract/metadata, revision 2024-07-22; PDF access failed for the parallel reader. CCS version has the DOI above.

**Who is behind it.** Maryland, HKUST and Google-affiliated cryptographers. Bibliography helper verified the proceedings record and returned `retracted: false` on 2026-10-13; full methods remain unread.

## Facts
- For VGG-11, the updated abstract gives "15" minutes per iteration, "1.63" MB proof and "130" milliseconds verification. As of July 2024; original reported benchmark, 10M parameters and batch 16. ^f1

## Views
- Authors propose succinct, private proofs that committed data produced a committed model through prescribed gradient steps (Abstract). ^v1

## Summary
The Kaizen construction combines per-iteration sumcheck proofs with recursive composition. Proof size and verifier runtime remain independent of iteration count; the prover still incurs substantial cost. This is cryptographic execution evidence, without a semantic assertion that the committed training recipe excludes backdoors.

## Key numbers
- 10M parameters, batch 16, 15 minutes/iteration, 1.63MB, 130ms (Abstract; f1).

## Methods and limits
Landing-page evidence only; no frontier-scale training result verified. Use these revised figures rather than the older optimistic-training paper's comparison.

## Full-text availability and editions

Unavailable in this pass: the IACR PDF and versions routes, ACM publication route and bibliography helper's open-access DOI route returned HTTP 403 on 2026-10-13; Katz's author list points back to IACR and the authors' Kaizen repository supplied no alternative paper. This is an access failure, not evidence of a redistribution prohibition. The [ePrint page](https://eprint.iacr.org/2024/162) remains readable, names CC BY and dates the last of five revisions to 2024-07-22. The helper's frontmatter date 2024-12-02 and license-policy URL describe the proceedings record; they do not replace the ePrint edition's date or its CC BY notice. No full-text artifact was made and no PDF methods were added.
