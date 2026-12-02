---
type: "source"
kind: "standard"
title: "OpenSSF Model Signing (OMS) Specification"
author: ["OpenSSF AI/ML Working Group"]
publisher: "OpenSSF"
link: "https://github.com/ossf/model-signing-spec"
license: "Apache-2.0"
accessed: "2026-10-13"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# OpenSSF Model Signing (OMS) Specification

**Provenance.** Official specification repository README and scope read after following NVIDIA NIM's standard reference. No date displayed; detailed conformance corpus not executed.

**Who is behind it.** OpenSSF AI/ML Working Group and industry partners, promoting supply-chain integrity.

## Facts

- OMS defines a "detached signature file" and supports bare keys, certificate chains and Sigstore identity signing (OMS Specification). As of access 2026-10-13; original format description. ^f1
- The manifest lists file hashes and a "digital signature that covers the entire manifest" (OMS Signature Format). Same as-of; original description. ^f2
- The repository contains verifier test cases but "does not contain any signing or verification programs" (Objective and Scope). Same as-of; original implementation/specification distinction. ^f3

## Views

- OpenSSF recommends signing for artifact integrity and accountability, while explicitly disclaiming privacy, safe behavior and access-control guarantees (What Model Signing is NOT). Its broader lineage/compliance marketing must not be read as proof of truthful training history. ^v1
