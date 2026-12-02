---
type: "source"
kind: "webpage"
title: "Secure Key Release feature with AKV and Azure Confidential Computing (ACC)"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/confidential-computing/concept-skr-attestation"
accessed: "2026-10-15"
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

# Secure Key Release feature with AKV and Azure Confidential Computing (ACC)

**Provenance.** Official concept and flow page; read implementation steps and FAQs from helper text. Earlier guessed /secure-key-release URL returned 404.

**Who is behind it.** Microsoft explains its own Key Vault Premium/Managed HSM integration; not an independent key-confinement assessment.

## Facts
- SKR releases an "HSM protected key" to an attested TEE; the key's release policy is set at exportable-key creation (opening; Step 3). As of 2026-10-15; original service design. ^f1
- A release policy requires claims "in addition to authorization" (Step 2). Same date; original access condition. ^f2
- The page now allows tokens from another attestation authority meeting specified structure, OIDC, claims and certificate-chain requirements, "currently DigiCert" (attestation-provider FAQ). Same date; original requirement. Its opening MAA-only description is broader than this later qualification. ^f3
- SKR policies cannot currently attach to "certificates and secrets" (final FAQ). Same date; original feature limit. ^f4

## Views
- Library inference: withholding future release and reading a key already provisioned into a running TEE are separate powers. A release policy is not a memory-escrow or forensic-export mechanism. ^v1

## Summary
SKR extends normal Key Vault authorization with an attestation condition. An application proves properties of its execution environment and, when both identity authorization and the key-release policy permit, receives key material inside the TEE. Confidential compute is what protects the released key from the host afterward.

The page distinguishes this service feature from a requirement to use confidential compute: non-confidential Trusted Launch VMs can also supply suitable MAA claims, but do not gain the same host protection for released material. A policy accepting only general platform compliance need not identify a specific approved workload. Actual enforcement needs the chosen claims and expected application measurements.

The document does not specify a provider or law-enforcement override that exports an arbitrary tenant's in-memory keys. Conversely, it is not proof that every policy manager, attestation authority, HSM administrator or tenant application is resistant to compelled cooperation. The selected trust and administrative boundaries remain material.

## Key numbers
- Two named offerings: Key Vault Premium and Key Vault Managed HSM (SKR support).
- Key RELEASE support is described for API 7.3-integrated SDKs (FAQ).

## Methods and limits
Documentation inspected; examples not executed. The page's MAA-only sentence and its alternative-authority FAQ should be read together, not silently reconciled.
