---
type: source
kind: post
title: "Verifying Rust cryptography in SymCrypt, from standards to code"
author: ["Ho, Son", "Fournet, Cédric", "Delignat-Lavaud, Antoine", "Lee, Samuel", "Fisher, Jason", "Krynitsky, Jessica"]
issued: 2026-07-13
publisher: "Microsoft Research"
link: "https://www.microsoft.com/en-us/research/blog/verifying-rust-cryptography-in-symcrypt-from-standards-to-code/"
tier: 2
bib: page
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Verifying Rust cryptography in SymCrypt, from standards to code

## Provenance

Found through Microsoft maintained-project searches. Read the full engineering article and the public branch's [verification README](https://github.com/microsoft/SymCrypt/blob/c2e575ace0ea4b6b7a4184c1f19b81d1d5b2b5be/README-VERIFIEDCRYPTO.md), fetched using the supplied helper. GitHub API identified that branch snapshot on October 15. No local proof build was run.

## Who is behind it

Microsoft Research scientists and SymCrypt engineers/program management report their own work on Microsoft's production library. Their direct project responsibility strengthens integration evidence, while their claimed economic benefit is not an independent evaluation.

## Facts

- The release includes complete proofs for Rust ML-KEM and SHA3 code used in "insiders builds of Windows today" (What we are releasing). Original Microsoft account, July 13, 2026; wider Windows/Linux production integration is described as continuing. ^f1
- Agents assist with standards-to-specification translation and "repairing proofs after refactors" (Agentic proofs). Human review remains focused on statements, standards correspondence and assumptions. Original account, July 2026. ^f2
- The branch README reports replay "in about 15'" (§1); §2 counts 1,656 Rust/15,211 proof-and-property lines for SHA3/SHAKE, and 2,125/37,989 for ML-KEM. These describe the artifact and checker runtime, not AI-attributable labor saved. Original snapshot, accessed October 15, 2026. ^f3
- The README explicitly excludes "leakage resistance" (§3), while trusting the Rust compiler, Aeneas/Charon translation, intrinsic models, Lean checking and specification alignment. Original scope statement, same snapshot. ^f4

## Views

- Ho and colleagues argue agent use changes verification economics (Agentic proofs), because engineers can focus on specifications, automation and review. The article gives no human-hours baseline, accepted-AI proof count or defect-rate comparison supporting the magnitude of that claim. ^v1

## Summary

This is stronger maintained-project evidence than proving isolated functions drawn from a production codebase. Microsoft reports AI assistance within an evolving cryptographic library and identifies code in Windows Insider builds. The public branch provides standards-derived specifications, proof artifacts, extraction provenance and pinned tool versions.

The quantitative information does not answer the causal productivity question. Fifteen minutes measures replay of completed proofs. Thousands of proof lines measure artifact size. Neither measures how much specialist work AI eliminated, how much review it introduced or how often generated work was rejected. The article provides no matched human workflow, defect tally or systematic provenance census for AI-written proofs.

Its security claim is functional correctness and panic freedom within explicit models and assumptions. Constant-time coding practice is separately described; leakage resistance is not part of the proved theorem.

## Key numbers

- README §§1–2: about fifteen-minute Lean replay; SHA3/SHAKE 1,656 Rust and 15,211 proof/property lines; ML-KEM 2,125 and 37,989 (f3). Normative specification columns exclude supporting lemmas and tests.

## Methods and limits

Builder report plus public artifact documentation. Branch rather than independently verified release deployment; no artifact execution or independent source-to-binary correspondence audit here. Counts do not identify AI's contribution.
