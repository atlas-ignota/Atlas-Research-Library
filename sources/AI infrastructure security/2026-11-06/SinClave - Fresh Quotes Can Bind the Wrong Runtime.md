---
type: source
kind: paper
title: "SinClave: Hardware-assisted Singletons for TEEs"
author:
  - Gregor, Franz
  - Krahn, Robert
  - Quoc, Do Le
  - Fetzer, Christof
issued: 2023-11-05
publisher: arXiv
link: http://arxiv.org/abs/2311.02697
arxiv: "2311.02697"
accessed: 2026-11-06
license: CC BY 4.0
tier: 2
areas:
  - AI infrastructure security
topics: ["Security assessments of confidential AI serving"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SinClave: Hardware-assisted Singletons for TEEs

## Provenance

Original arXiv v1 / Middleware 2023 author version (5 November 2023), found in the dot draft; attack, construction, assumptions and evaluation sections checked. Read version: https://arxiv.org/pdf/2311.02697v1. No artifact execution or current-platform testing.

Read edition: [https://arxiv.org/pdf/2311.02697v1](https://arxiv.org/pdf/2311.02697v1).

## Who is behind it

Gregor at Scontain GmbH, Krahn and Fetzer at TU Dresden; Do Le Quoc at Huawei Research and performed work at TU Dresden. EU Horizon Europe Cloudskin/Neardata/AI-Sprint, DFG and German education/research ministry6G-Life support disclosed (printed pp.11–12). Framework-affiliated authors test their own protection, with relevant vendor interests.

## Facts

- Python/NodeJS in SCONE and Python in SGX-LKL permit attacker-controlled runtime reuse: "the quote is valid", yet an impersonator obtains the requested configuration. The demonstrated failure is configuration/channel binding, rather than signature forgery. (3.3.1, p.6; 3.3.2, pp.6–7). As of 2023-11-05; original author research/account. ^f1
- SinClave measures an instance page with a unique "attestation token" and the verifier’s identity. The verifier recomputes the expected individualized measurement and tracks one-time use; the enclave accepts configuration only from its intended verifier. (4.4, p.8). As of 2023-11-05; original author research/account. ^f2
- The model assumes the SGX implementation "is not exploitable", trusts attestation infrastructure and treats developer/signer/user systems as benign. (2.3, p.4). As of 2023-11-05; original author research/account. ^f3
- Microbenchmarks take "20 samples" after three-second warm-up over at least 120 seconds, on one Xeon E-2288G with SCONE 5.3.0. Python/OpenVINO/PyTorch-CIFAR10 overheads are 1.03%/2.49%/13.2%, not attack-rejection rates. (5.1–5.2, p.9; 5.3, pp.10–11). As of 2023-11-05; original author research/account. ^f4

## Views

- Gregor and colleagues argue that remote attestation must identify the intended enclave instance and verifier, rather than only an initial executable measurement. Their singleton construction addresses runtime reuse under its trust assumptions; inspected sections do not supply a quantified post-fix adversarial rejection rate. ^v1

## Summary

SinClave studies a failure in attesting reusable enclave runtimes. An enclave can have an acceptable initial measurement while attacker-controlled configuration makes it produce reports for an impersonator. A verifier may see a fresh authentic quote and an apparently bound channel, then release configuration or secrets to the wrong runtime endpoint. The attack requires no forged hardware signature and is not a demonstrated storage-rollback attack.

The proposed construction adds a verifier-generated token and verifier identity to a measured instance page. Expected measurements then identify a single instance, and token tracking detects repeated attestation (§4.4). This connects an approved runtime to the intended verifier and configuration channel. The argument assumes benign developer, signer and user systems, trusted attestation infrastructure and unexploitable SGX hardware (§2.3).

Evaluation measures costs on one CPU platform and selected SCONE workloads. Reported overheads range from 1.03% for Python to 13.2% for the PyTorch-CIFAR10 workload (§5.3). These are performance findings. No attack repetition denominator or quantified corrective rejection-rate experiment was located in the inspected sections. The historical CPU-runtime result should not be treated as a current confidential-VM or GPU-serving validation.

## Key numbers

- One Xeon E-2288G; SCONE 5.3.0; microbenchmarks take 20 samples after 3 s warm-up for at least 120 s (§§5.1–5.2).
- Python 1.03%, OpenVINO 2.49%, PyTorch-CIFAR10 13.2% overhead (§5.3).

## Methods and limits

- Vendor/framework-affiliated authors evaluate their own solution; no independent replication or modern GPU test here.
- Performance evaluation and architectural reasoning do not provide a measured post-fix adversarial success denominator.
