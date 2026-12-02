---
type: "source"
kind: "paper"
title: "Secure Overlay Cloud Storage with Access Control and Assured Deletion"
author: ["Tang, Yang","Lee, Patrick P.C.","Lui, John C.S.","Perlman, Radia"]
issued: "2012-11"
publisher: "IEEE Transactions on Dependable and Secure Computing"
link: "https://dx.doi.org/10.1109/TDSC.2012.49"
doi: "10.1109/tdsc.2012.49"
edition: "Journal article, volume 9(6), pp. 903–916; author-hosted 14-page manuscript with local pagination"
original: "https://www.cse.cuhk.edu.hk/~cslui/PUBLICATION/tdsc12_tech.pdf"
accessed: "2026-10-20"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Secure Overlay Cloud Storage with Access Control and Assured Deletion

**Provenance.** Imported from dot escher's Secure Overlay Cloud Storage with Access Control and Assured Deletion.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected manuscript§3.2–3.4,§4,§6.1.1; no complete proof audit. Import qualifications: Preserve manuscript local page numbers rather than journal pagination. Treat secure erasure of key shares as prerequisite, not measured outcome.

**Who is behind it.** CUHK and Intel authors design and evaluate their own FADE proof of concept. No independent erasure certification or implementation audit.

## Facts

- Threshold key availability requiresMofNshares; assured deletion assumesN−M+1 key managers securely erase revoked control keys. Exact excerpt: "at least N −M +1 out of N key managers must securely erase" (§3.4 Assumptions, manuscript pp.4–5). As of 2012 design; Original protocol assumptions, not observed erasure proof. ^f1
- The prototype's basic-design evaluation uses a single key manager withoutABE and reports combined metadata/crypto overhead of 4.1%upload and 0.7%download for 10 MB. Exact excerpt: "we use a single key manager and do not involve ABE" (§6.1.1 Evaluation of Basic Design / ExperimentA.1, manuscript p.10). As of 2012 experiment; Original author experiment. ^f2

## Views

- Tang et al.: An overlay can combine fine-grained access control and assured deletion at modest overhead. Reasoning: Cryptographic key revocation plus an S3 proof-of-concept. Confidence/limits: Conditional on trusted managers, threshold erasure and client key handling. ^v1

## Summary

FADE encrypts cloud-stored files under policies whose control keys are managed independently of the cloud. The threshold scheme tolerates some unavailable managers for access but requires sufficient independent erasures to make data unrecoverable. The authors benchmark a prototype atopS3 and report low overhead for large files, using ten-trial averages. The assurance rests on fail-stop managers, discarded raw client keys and nondisclosure of plaintext exports. Byzantine manager behavior is excluded. Its measurements show cost under those assumptions, rather than independent certification of real-world deletion.

## Key numbers

- Threshold key availability requiresMofNshares; assured deletion assumesN−M+1 key managers securely erase revoked control keys. (§3.4 Assumptions, manuscript pp.4–5).
- The prototype's basic-design evaluation uses a single key manager withoutABE and reports combined metadata/crypto overhead of 4.1%upload and 0.7%download for 10 MB. (§6.1.1 Evaluation of Basic Design / ExperimentA.1, manuscript p.10).

## Methods and limits

Abstract/byline, design assumptions and selected evaluation text read; figures and table alignment not visually verified. CUHK/Intel authors self-evaluate. No recovery experiment or artifact run.

## Other versions and related editions

- https://doi.org/10.1109/TDSC.2012.49
