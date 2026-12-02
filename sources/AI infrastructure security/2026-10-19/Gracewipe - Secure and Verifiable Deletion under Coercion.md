---
type: "source"
kind: "paper"
title: "Gracewipe: Secure and Verifiable Deletion under Coercion"
author: ["Zhao, Lianying","Mannan, Mohammad"]
issued: 2015
publisher: "Proceedings 2015 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2015.23258"
doi: "10.14722/ndss.2015.23258"
accessed: "2026-10-19"
license: "Noncommercial reproduction permitted with notice and full citation on first page (NDSS 2015 source notice)"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Gracewipe: Secure and Verifiable Deletion under Coercion

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Gracewipe - Secure and Verifiable Deletion under Coercion.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Author-hosted 16-page NDSS 2015 PDF.

**Who is behind it.** Concordia Institute for Information Systems Engineering, Concordia University. Mannan partly supported by NSERC Discovery Grant and FRQNT Programme établissement de nouveaux chercheurs. Authors evaluate their own prototypes.

## Facts

- Implemented two prototypes using TrueCrypt and a Seagate self-encrypting drive, with TPM and Intel TXT. Exact excerpt: "We implement two prototypes of Gracewipe" (Abstract, printed p.1). As of 2015. Original prototype account. ^f1
- Attestation signs measurements and a verifier nonce; it concerns the deletion procedure, not every extant data copy. Exact excerpt: "a requested set of PCRs, and a veriﬁer-provided" (IV-D, Attestation with TPM Quote, printed p.8). As of 2015. Original protocol/prototype description. ^f2
- The declared deletion scope is only the captured copy. Exact excerpt: "the copy that the adversary has captured" (VIII(g), User diligence, printed p.12). As of 2015. Original scope disclosure. ^f3

## Views

- Zhao and Mannan propose verifiable deletion under coercion while explicitly narrowing deletion to the copy captured by the adversary (VIII(g)). They do not claim that attestation erases every prior copy. ^v1

## Summary

Gracewipe combines deletion prototypes with remote attestation intended to give a verifier evidence about the deletion procedure. The checked passages establish that two prototypes were implemented and identify measurements and verifier freshness as elements of the attestation description. The authors’ own scope qualification is central: the procedure concerns a particular captured copy, not universal elimination of information. That separates evidence that a specified deletion program ran from evidence that no other key, plaintext or duplicate survives. The import did not audit the code, reproduce deletion tests, inspect storage remanence or validate the physical and platform assumptions. Consequently the note records a historical technical proposal and prototype evidence, not a present secure-deletion guarantee for model weights. The author-hosted edition includes express noncommercial reproduction permission subject to retaining its notice and citation.

## Methods and limits

Read abstract, attribution/copyright, IV-D and VIII(g), and sampled implementation/limitations passages. No code audit, replication or visual diagram inspection. Two checked substantive draft facts plus copy-scope limitation verified.

## Source and versions

- https://ccsl.carleton.ca/~lzhao/vi-secdelete-post.pdf
- https://www.ndss-symposium.org/ndss2015/ndss-2015-programme/gracewipe-secure-and-verifiable-deletion-under-coercion/
