---
type: "source"
kind: "paper"
title: "Memoir: Practical State Continuity for Protected Modules"
author: ["Parno, Bryan","Lorch, Jacob R.","Douceur, John R.","Mickens, James","McCune, Jonathan M."]
issued: 2011-05
publisher: "2011 IEEE Symposium on Security and Privacy"
link: "http://dx.doi.org/10.1109/SP.2011.38"
doi: "10.1109/sp.2011.38"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Memoir: Practical State Continuity for Protected Modules

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: PDF title/abstract/introduction, adversary assumptions, selected §§III–VI and proof/implementation passages.

[Read edition](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/memoir.pdf). Other versions/routes of this work: [publisher / author copy](https://www.microsoft.com/en-us/research/publication/memoir-practical-state-continuity-for-protected-modules/); [publisher / author copy](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/memoir.pdf).

## Who is behind it

Microsoft Research and Carnegie Mellon researchers evaluate their own TPM/Flicker prototype. No funding statement was established in the inspected passages.

## Facts

- Memoir requires deterministic services; the authors discuss supplying time as input and using a seeded deterministic PRNG. Exact wording: "be deterministic" (§III-A, PDF p. 5). As of 2011; original source. ^f1
- Memoir-Opt requires a UPS because it cannot handle an unexpected power failure without a checkpoint warning. Exact wording: "requires an Uninterruptible Power Supply" (§III opening, PDF p. 5). As of 2011; original source. ^f2
- The authors describe machine-checked TLA+ safety proofs for protocol specifications; the separate implementation is in C. Exact wording: "formal safety proofs" (§IV, PDF pp. 10–11). As of 2011; original source. ^f3

## Views

- Parno et al.: Argue protected computation needs persistent state continuity as well as confidentiality/integrity, and that deterministic replay plus concise trusted history can provide continuity with minimal TCB. Confidence not quantified. (§I introduction). ^v1

## Summary

Memoir addresses continuity of a protected service’s state across crashes and malicious storage rollback. It binds a concise trusted history to deterministic execution and recovery from saved inputs/state. Memoir-Basic uses durable TPM state; Memoir-Opt reduces NVRAM writes but requires warning before power loss. The paper distinguishes machine-checked protocol safety proofs from its Linux/Flicker implementation. The inspected implementation account leaves checkpoint-handler integration unfinished.

## Methods and limits

Linux/Flicker TPM prototype; proof applies stated specifications. Trusts correct isolation/module and TPM; excludes DoS and sophisticated physical hardware attacks. §V-A explicitly leaves checkpoint SMI handler integration unimplemented; modern deployments not evaluated.
