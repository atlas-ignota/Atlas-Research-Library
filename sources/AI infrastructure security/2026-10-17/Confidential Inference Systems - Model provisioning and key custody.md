---
type: "source"
kind: "report"
title: "Confidential Inference Systems: Design principles and security risks"
author: ["Pattern Labs","Anthropic"]
issued: "2025"
publisher: "Pattern Labs and Anthropic"
link: "https://assets.anthropic.com/m/c52125297b85a42/original/Confidential_Inference_Paper.pdf"
report-number: "Version 1.0"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Confidential Inference Systems: Design principles and security risks

**Provenance.** Read v1.0's overview/scope, accelerator limitations, reference design, model provisioning and related threat scenarios. Canonical PDF redirects to https://www-cdn.anthropic.com/8bdb51c584ff7c2eaa286e44311b0a45b57c3ec4.pdf. Found through Anthropic's confidential-inference research announcement. Existing [[Irregular frontier AI security - 2025 financing and confidential inference]] links this distinct work but does not replace it.

**Who is behind it.** AI-security company Pattern Labs and model developer Anthropic; jointly authored design guidance, not an independent audit of Anthropic deployment.

## Facts
- The reference flow copies encrypted parameters to an enclave, establishes a secure KMS channel such as TLS, verifies a "signed ephemeral public key" in an attestation and returns a key encrypted to the enclave's ephemeral public key (pp.16–17). June 2025; original reference design. ^f1
- Provisioning aims for weights "only decrypted within the confidential boundary" (p.18). Same date/status. ^f2
- Training/finalization and "insecure backups" are outside its scope (p.6); inter-accelerator connections are outside the accelerator discussion's scope (p.12). Same date; original limitations. ^f3

## Views
- The authors warn that cloud-native KMS policy-edit privileges can defeat model confidentiality, and compare external or enclave-resident KMS alternatives (pp.19–20); architectural reasoning, not a measured breach rate. ^v1

## Summary
The report separates protected inference inputs from protected model parameters. Its provisioning model connects storage ciphertext, attestation and decryption-key custody, explaining why a transport-encrypted network alone is insufficient against privileged cloud actors. It describes design choices, not a current checkpoint-transfer census.

## Key numbers
- Version 1.0, June 2025.

## Methods and limits
Reference design and qualitative threat analysis; no production performance, deployed coverage or end-to-end transfer audit.
