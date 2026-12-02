---
type: source
kind: paper
title: "Who Verifies the Verifiers? Lessons Learned From Formally Verified Line-Point Zero-Knowledge"
author: ["Oechsner, Sabine", "Pereira, Vitor", "Scholl, Peter"]
issued: 2025-10-06
publisher: "IACR Communications in Cryptology"
journal: "IACR Communications in Cryptology"
volume: "2"
issue: "3"
pages: "1–24"
edition: "Final publisher edition"
doi: "10.62056/a0wa0lmol"
license: "CC BY 4.0"
link: "http://dx.doi.org/10.62056/a0wa0lmol"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Formal verification of AI infrastructure"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-title: "Who Verifies the Verifiers?"
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Who Verifies the Verifiers - Model Boundaries and Partial Correction.md"
---

# Who Verifies the Verifiers? Lessons Learned From Formally Verified Line-Point Zero-Knowledge

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Final October 2025 [publisher edition](https://cic.iacr.org/p/2/3/24/pdf); §§1–6 read, not independently proof-checked.

The importer checked facts f1 and f4 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://cic.iacr.org/p/2/3/24/pdf). The DOI record abbreviates the title to the question; the document's full subtitle is retained. It is the same work, not a title/identifier mismatch. Bibliography verified with the library bib helper using `10.62056/a0wa0lmol`; identifier lookup and retraction flag succeeded.

## Who is behind it
VU Amsterdam/Aarhus/independent cryptographers; Pereira coauthored the criticized implementation. Expertise and reputational interests, not wholly independent review.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- An implemented "malicious prover in OCaml" induced false-statement acceptance; trial counts unreported (§3.2, p.13). Source as of 2025-10-06. ^f1
- After disclosure, developers restored the missing check, removed the restrictive adversary axiom and "reproved soundness" (§§3.3–3.4, pp.14–15). Source as of 2025-10-06. ^f2
- Wrapper integration exposed secret inputs: "pitfalls of the workflow", not a code-extraction defect (§1.2, p.4; §5, pp.17–18). Source as of 2025-10-06. ^f3
- At publication, "only the soundness proof vulnerability" was fixed; zero-knowledge modeling remained unresolved (Disclosure, p.3). Source as of 2025-10-06. ^f4

## Views
Authors advocate explicit paper-to-model mappings (§6). Library inference: valuable audit-and-correction evidence, not grounds to dismiss formal verification. ^v1

## Summary
The case study traces exploitable implementation behavior to the formal model's assumptions and workflow. A false-statement attack was implemented, and soundness was subsequently reproved after correction. Other zero-knowledge issues remained. The result motivates reviewing what a proof actually states and covers, without implying that EasyCrypt or formal verification generally failed.

## Key numbers and locations
- One LPZKimplementation examined; soundness correction and unresolved zero-knowledge issue are separate publication-time outcomes (§3; Disclosurep.3; f 1, f 4).

## Methods and limits
One implementation’s models, code and counterexamples; not an EasyCrypt failure or all LPZK variants. No AI deployment or production exploit evidence. Code and proofs not rerun.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f4 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
