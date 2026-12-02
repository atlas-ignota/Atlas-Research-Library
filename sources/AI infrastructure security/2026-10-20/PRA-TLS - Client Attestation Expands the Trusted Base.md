---
type: "source"
kind: "paper"
title: "PRA-TLS: Attestation of a Client Application for TEE"
author: ["Sasaki, Reina","Ishikawa, Yutaka","Takefusa, Atsuko","Oguchi, Masato"]
issued: "2026-10-05"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.06061"
arxiv: "2610.06061"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PRA-TLS: Attestation of a Client Application for TEE

**Provenance.** Imported from the October 20 Escher dot draft; checked arXiv v1 HTML, with emphasis on §§4, 6 and 7. The bibliography helper verified the same work. The unversioned arXiv record and pinned v1 HTML are versions of this single work.

**Edition read.** [Pinned arXiv 2610.06061v1](https://arxiv.org/html/2610.06061v1).

**Who is behind it.** Researchers at Ochanomizu University, ROIS, Otsuma Women's University and the National Institute of Informatics present their own protocol and SGX prototype. JST K Program grant JPMJKP24U4 is acknowledged. No independent deployment validation was checked.

## Facts

- The attestation trusted base includes firmware, bootloader, Linux kernel and Attester Daemon; the daemon is assumed to remain unmodified and "maintains its integrity throughout runtime" (§4.1). Compromise of that base is excluded. As of v1, 2026-10-05; original threat model. ^f1

- The formal model excludes a complete enclave/TLS implementation: "we omit the modeling of remote attestation for the TEE Application" and represent TLS as a secure communication channel (§6.3). Tamarin's reported properties concern this model. As of v1, 2026-10-05; original modeling scope. ^f2

- Median latency was 1,301 ms for PRA-TLS and 2.758 ms for standard TLS: "the median latency of PRA-TLS was 1301 ms" (§7.3, prose following Table 6). PRA-TLS dynamically generated certificates, whereas the TLS comparator used a static certificate; the baseline also excluded certificate key generation. As of v1, 2026-10-05; original prototype measurements and comparison conditions. ^f3

## Views

- Sasaki and colleagues propose extending enclave identity checks to the application that invokes the enclave, because an untrusted caller can undermine the boundary (§§1, 3). Reboot/crash attestation continuity is explicitly future work (§8), rather than a delivered property. ^v1

## Summary

PRA-TLS extends RA-TLS with a trusted daemon that measures the caller application and its execution environment. Its contribution is an additional attested boundary around a client that would otherwise remain outside the enclave's assurance. The change also expands what must be trusted: the kernel, boot chain and daemon must remain intact. A Tamarin model reports replay, forgery, relay and session-correspondence properties under those assumptions; it omits detailed enclave attestation and abstracts TLS. The SGX proof of concept demonstrates feasibility but adds substantial handshake time: the checked median is 1,301 ms versus 2.758 ms (§7.3). Because the comparison also changes certificate/key generation, this is not an isolated estimate of attestation cost. Evidence continuity through crashes and reboots remains proposed work. Client identity and evidence authenticity do not themselves establish safe arguments, correct application semantics or acceptable model behavior. The distinction between code measurement and correct execution matters here: the implemented component can help establish which caller is present under its assumptions, while leaving semantic safety to other controls. The authors do not remove privileged software from the trusted base. Their formal analysis is useful evidence of specified protocol properties, but the checked model is not a proof of the entire implementation stack.

## Key numbers

- Median handshake latency: PRA-TLS 1,301 ms; standard TLS 2.758 ms (§7.3, prose checked against Table 6).

## Methods and limits

Model properties are conditional on the specified trusted base and abstractions; implementation correctness was not proven by this import. Code, Tamarin artifacts and performance experiments were not independently audited or replicated.
