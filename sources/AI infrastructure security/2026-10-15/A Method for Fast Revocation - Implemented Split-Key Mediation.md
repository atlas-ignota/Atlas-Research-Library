---
type: "source"
kind: "paper"
title: "A Method for Fast Revocation of Public Key Certificates and Security Capabilities"
author: ["Boneh, Dan","Ding, Xuhua","Tsudik, Gene","Wong, Chi Ming"]
issued: "2001-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/events/sec01/full_papers/boneh/boneh.pdf"
accessed: "2026-10-15"
license: "Noncommercial educational/research reproduction permitted with copyright notice"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
container-title: "10th USENIX Security Symposium"
edition: "Final proceedings PDF, twelve paper pages plus conference cover"
reviewed-url: "https://www.usenix.org/events/sec01/full_papers/boneh/boneh.pdf"
---

# A Method for Fast Revocation of Public Key Certificates and Security Capabilities

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Read final proceedings text; official HTML cross-checked.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.usenix.org/events/sec01/full_papers/boneh/boneh.pdf>).

## Who is behind it
Stanford/UCI researchers; DARPA-funded prototype developers evaluating their implementation.

## Facts
- Split-key RSA requires an online mediator's cooperation. Its revocation list is checked on "every service request" (§§2–3). As of 2026-10-15 reading; original source account. ^c2i1209-01-f1
- The Eudora prototype denied a revoked-key request: "email cannot be signed" (§5.1, Figure 2). As of 2026-10-15 reading; original source account. ^c2i1209-01-f2
- Experiments used "one thousand iterations". Stateful 2048-bit signing took 178.3 ms on a 930 MHz Pentium III client with an 800 MHz mediator, across a regional network. Timing ran from message hashing through client signature verification (§6, Table 4). As of 2026-10-15 reading; original source account. ^c2i1209-01-f3

## Methods and limits
Trusted setup generates complete keys; protected shares and mediator availability matter. Mediator compromise defeats revocation (§§2.2,4). No administrator-request-to-enforcement clock is measured. Prior offline assistance is possible (§1.2); Library inference: withdrawal does not erase previously released capability. These historical measurements do not establish current cryptographic suitability.

## Views
Authors advocate medium-sized organizations, not Internet-wide deployment (§8). Implemented refusal supports the narrow mechanism; operation benchmarks do not establish organizational propagation guarantees. ^c2i1209-01-v1

## Summary

Boneh and colleagues implemented mediated RSA, splitting each private key between a user and an online security mediator. Because new signing/decryption operations need a mediator token, the mediator can enforce refusal after learning a revocation. An Eudora prototype displays refusal for a revoked key. Historical operation timings demonstrate practicality on contemporary machines, while trust in setup, protected shares and mediator availability remain essential; the study does not measure organization-wide revocation propagation.

## Key numbers

- 1,000 iterations per experiment (§6).
- 178.3 ms for stateful 2048-bit signing on the 930 MHz fast client; mediator 800 MHz (§6/Table 4).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §2.1 Immediate Revocation and §5.1, discussion of Figure 2. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

