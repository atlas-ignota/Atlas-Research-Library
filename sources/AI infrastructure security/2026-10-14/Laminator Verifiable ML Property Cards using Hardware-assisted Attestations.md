---
type: "source"
kind: "paper"
title: "Laminator: Verifiable ML Property Cards using Hardware-assisted Attestations"
author: ["Duddu, Vasisht","Järvinen, Oskari","Gunn, Lachlan J","Asokan, N"]
issued: "2024-06-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2406.17548"
arxiv: "2406.17548"
license: "arXiv perpetual non-exclusive license"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Laminator: Verifiable ML Property Cards using Hardware-assisted Attestations

## Provenance

Imported from `dot escher 2026-10-14/Laminator - Verifiable ML Property Cards and Attestation Trust Boundaries.md`. Two quoted fact blocks were checked against [arXiv v3, 2025-03-05; registry issued date is first submission](https://arxiv.org/html/2406.17548v3). The importer read the cited passages.

## Who is behind it

Waterloo and Aalto researchers evaluate their own SGX prototype. Relevant confidential-computing expertise; prototype self-evaluation does not establish external certification or production adoption.

## Facts

- The adversary model assumes "two roots of trust": the TEE manufacturer and external trusted certifiers (§3.1). Original design assumptions in v3, 2025-03-05. Attestation does not remove certifier trust. ^f1

- External certificates authorizing enclaves to assert properties are "hardcoded into the verifier" in the proof of concept (§5.3; related mapping in §5.2). Original implementation description in v3, 2025-03-05; this does not establish dynamic certificate-management support. ^f2

## Views

Duddu and colleagues propose signed ML property cards bound to datasets, models and computation. Their reasoning combines TEE attestations with external property certificates (§§4–5). Architectural evidence has moderate weight; certifier accuracy and enclave correctness remain separate premises, without stated numerical confidence. ^v1

## Methods and limits

The inspected evaluation uses tabular, image and text workloads on SGX (§6.1.1). Costs are evaluated within confidential execution, so they should not be read as frontier GPU costs.

## Import correction

Refined draft's broad 'authorizations' wording to external certificates for enclave property assertions; preserved v3 date separately from registry first submission. Unchecked draft numerical caution omitted.
