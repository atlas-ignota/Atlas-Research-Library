---
type: source
kind: webpage
title: "External key stores"
author: ["Amazon Web Services"]
publisher: "AWS Key Management Service Developer Guide"
link: "https://docs.aws.amazon.com/kms/latest/developerguide/keystore-external.html"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# External key stores

## Provenance
Official AWS implementation documentation, found while testing the split-key safeguard in MacAskill's international-project proposal. Read the entire fetched chapter, including the encryption workflow and cache exception, on 2026-10-15. No publication date appears in the chapter. The linked data-key lifecycle chapter is a separate work: [[AWS unusable KMS keys - Revocation does not detach a running volume]].

## Who is behind it
AWS documents its own commercially supplied service. Its sovereignty framing is a vendor claim; the concrete workflow and its stated limitations are stronger evidence than the label. No frontier-model deployment, multinational quorum, or seizure experiment is reported.

## Facts
- The external manager is customer controlled and outside AWS; AWS KMS cannot create, inspect, manage or delete its keys: "AWS KMS never interacts directly with your external key manager" (opening explanation). As of 2026-10-15; original vendor documentation. ^f1
- Encryption uses separate AWS and external backing keys. Neither party can decrypt the resulting double-encrypted ciphertext alone: "double encryption" (Shared responsibility model; Double encryption). As of access; original design description, conditional on the specified implementation. ^f2
- Disconnecting the external manager prevents new ciphertext decryption, but previously available data keys "continue to work" until resource deactivation or cache expiry (opening revocation discussion). As of access; original explicit exception. ^f3
- The illustrative workflow returns the plaintext data key to the AWS service; some services retain it for reuse while a resource runs: "cache the plaintext data key" (How external key stores work, steps 6–7). As of access; original workflow. ^f4

## Views
- AWS judges that additional operational burden and risks to availability/performance will exceed the security benefit for most workloads (opening discussion). It gives no measured failure probability or seizure-resistance estimate. ^v1
- Library inference: independent custody can deny future decryption without providing a kill switch for a workload that already holds a usable key or plaintext. The external root key need not leave its manager for this limitation to arise. ^v2

## Summary
AWS XKS is a deployed building block for custody outside the infrastructure provider. An external proxy can independently authorize requests, and a separate external cryptographic operation is necessary for new decryption. This is a substantive protection for encrypted artifacts.

The service nevertheless uses envelope encryption. The application service receives a plaintext data key and can retain it. Revoking the external backing key does not invalidate that retained key. An international AI project would therefore have to specify where the model is decrypted, who can inspect that environment, and what forces an already-running workload to stop. XKS alone does not answer those questions or implement a multinational threshold.

## Key numbers
- No measured revocation-to-workload-stop time is supplied. Cache duration is service specific (opening revocation discussion; linked lifecycle chapter).
- The external manager uses 256-bit AES keys (External key manager; External key).

## Methods and limits
Documentation rather than an independently tested deployment. The example concerns encrypted resources generally, not GPU memory, training checkpoints or model export. It does not claim to erase plaintext already obtained by an adversary.
