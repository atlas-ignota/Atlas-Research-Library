---
type: "source"
kind: "paper"
title: "HECKLER: Breaking Confidential VMs with Malicious Interrupts"
author: ["Schlüter, Benedict","Sridhara, Supraja","Kuhne, Mark","Bertschi, Andrin","Shinde, Shweta"]
issued: "2024-08"
publisher: "USENIX Association; 33rd USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity24/presentation/schl%C3%BCter"
arxiv: "2404.03387"
edition: "USENIX Security 2024 proceedings, pp. 3459–3476"
original: "https://www.usenix.org/system/files/usenixsecurity24-schluter.pdf"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# HECKLER: Breaking Confidential VMs with Malicious Interrupts

**Provenance.** Imported from dot escher's HECKLER - Breaking Confidential VMs with Malicious Interrupts.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Cover/byline, introduction, selected profiling/evaluation passages, TDX demonstration limitations and software-defense discussion; no exploit replication. The helper verifies the related April 4, 2024 arXiv preprint2404.03387. The inspected source is the August 2024 USENIX proceedings edition, whose displayed title/date/publisher are retained with bib: page. Import qualifications: Read edition is USENIX Security2024 pp. 3459–3476. Preserve proceedings date/title; root verifies related preprint2404.03387 separately. All retained figures supported by original prose, not flattened tables. Do not report inferred44.71% as observed deployment attack frequency or treat busy-loop TDX demonstration as unmodified workload.

**Who is behind it.** ETH Zurich systems-security authors evaluate their own research attack and software defenses; USENIX peer-reviewed proceedings. Funding not checked.

## Facts

- SEV-SNP OpenSSH evaluation profiles 392 VM boots; the 44.71% value is inferred candidate success probability with one injection. Exact excerpt: "we profile the behavior of OpenSSH over 392 VM boots." (8.2 OpenSSH, SEV-SNP, printed pp. 3469–3470). As of Published2024-08 edition; Original author-run profiling. ^f1
- TDX demonstrations inserted busy loops into the tested applications to simplify interrupt timing. Exact excerpt: "we use a busy loop in functions mm_answer_authpassword and pam_sm_authenticate for OpenSSH and sudo respectively." (7, Remark on Intel TDX;10.1 TDX Implementation). As of Published2024-08 edition; Original author-run prototype/defense evaluation. ^f2
- The authors tested both described TDX software defenses and report that each blocked their demonstrated attack on the patched versions. Exact excerpt: "We tested HECKLER on both these patched versions on Intel TDX and confirmed that the attack does not go through." (§10.1, TDX Implementation). As of 2024 proceedings edition; historical tested configurations; Original author-run patch tests, not current deployment validation. ^f3

## Views

- Schlüter et al.: Interrupt interfaces across the untrusted-hypervisor/trusted-guest boundary need filtering and validation. Reasoning: Initial attestation and encrypted memory do not authenticate all runtime inputs; tested mitigations differ across platforms. Confidence/limits: Historical proof-of-concept and patch tests; not current-fleet assurance. ^v1

## Summary

ETH Zurich researchers demonstrate integrity/confidentiality failures through a runtime interface that remains controlled by an untrusted hypervisor in confidential VM systems. Selected evaluations include OpenSSH profiling over 392 SEV-SNP VM boots, yielding a 44.71% candidate-based success probability for one injection, rather than a field incidence rate. TDX demonstrations used application busy loops because orchestration was simplified; both evaluated software defenses blocked that demonstration. AMD-side patches remained incomplete for the tested attack surface. The paper identifies a runtime-input boundary, not physical custody, key extraction or measured compromise of frontier-model weights.

## Key numbers

- SEV-SNP OpenSSH evaluation profiles 392 VM boots; the 44.71% value is inferred candidate success probability with one injection. (8.2 OpenSSH, SEV-SNP, printed pp. 3469–3470).

## Methods and limits

Authors evaluate their own proof-of-concept on specified historical hardware/software. Simplified applications, workload-specific profiling and limited TDX access restrict generalization; code, figures and current patches not independently checked.

## Other versions and related editions

- https://arxiv.org/abs/2404.03387
