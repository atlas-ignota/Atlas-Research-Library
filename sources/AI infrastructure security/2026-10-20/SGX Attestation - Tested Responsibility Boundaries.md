---
type: "source"
kind: "paper"
title: "Clarifying CPU Vendor’s Responsibilities for Remote Attestation with Intel SGX"
author: ["YAGAWA, Takashi","TERUYA, Tadanori","OHARA, Kazuma","SUZAKI, Kuniyasu","ABE, Hirotake"]
issued: "2026-03-01"
publisher: "IEICE Transactions on Fundamentals of Electronics, Communications and Computer Sciences"
link: "http://dx.doi.org/10.1587/transfun.2025CIP0027"
doi: "10.1587/transfun.2025cip0027"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Clarifying CPU Vendor’s Responsibilities for Remote Attestation with Intel SGX

**Provenance.** Imported from dot escher's SGX Attestation - Tested Responsibility Boundaries.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Two XeonGold 6338 CPUs, SGXSDK 2.19/DCAP 1.16, Ubuntu 20.04.5, DellBIOS 1.6.5. Single tested configuration. Exact excerpt: "Secure Boot is deactivated for reasons of simplicity." (§4.4 Attack Experiment). As reported in the edition dated 2026-03-01; Original experiment ^f1
- PCE rejects the selected counterfeit-QE 3 impersonation attempt; not a general impossibility of third-party enclaves or universal attestation robustness. Exact excerpt: "this attack would not succeed" (§4.4 Attack Experiment). As reported in the edition dated 2026-03-01; Original experiment ^f2

## Views

- Authors locate CPU/evidence guarantees with Intel and verification with third parties. Conclusion requires trustworthy verification. Side channels excluded and crypto primitives/implementations assumed secure (§3.1). TDX practical validation remains future work (§5.1). Source authors/organization: YAGAWA, Takashi; TERUYA, Tadanori; OHARA, Kazuma; SUZAKI, Kuniyasu; ABE, Hirotake. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

The authors compare attestation responsibility boundaries and report one unsuccessful counterfeit-quoting-enclave test. Trusted verification remains a separate requirement.

## Methods and limits

Original HTML metadata, §§3–5 and conclusion; figures/code/deployment not tested Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://globals.ieice.org/en_transactions/fundamentals/10.1587/transfun.2025CIP0027/_f)
- [Other linked edition or publication record](http://dx.doi.org/10.1587/transfun.2025CIP0027)
- [Other linked edition or publication record](https://www.jstage.jst.go.jp/article/transfun/advpub/0/advpub_2025CIP0027/_pdf)

## Reproduction

plain "All rights reserved" and no reuse licence verified. The page also prohibits "Unauthorized use" of originals and translations. [IEICE Provisions on Copyright](https://www.ieice.org/eng/copyright/files/copyright.pdf), printed p.3, Article 5(3), requires third-party permission; Article 5(5) exempts licensed CC works. No article-specific CC exemption was verified.
