---
type: "source"
kind: "paper"
title: "EnclaveScale: Hardware-Assisted Edge-DP for Secure Data Centre Power Telemetry"
author: ["Dang, Hung","Nguyen, Tue","Vo, Minh"]
issued: "2026-06-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.09163"
arxiv: "2606.09163"
accessed: "2026-10-16"
license: "CC BY-NC-ND 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2606.09163v1"
---

# EnclaveScale: Hardware-Assisted Edge-DP for Secure Data Centre Power Telemetry

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2606.09163v1); arXiv v1, targeted main HTML §§2–3,6.5; supplements and artifacts not examined. Selected reading; no independent reproduction.

## Who is behind it

Van Lang University, Appota and FPT byline; authors' evaluation. No research funding statement encountered.

## Facts

- The evaluated ingestion uses a software responder; hardware-native SPDM and attested I/O belong to the proposed architecture. "software shim" (§3.2, HTML line 132). original implementation description, as of v1; read edition as of 2026-06-08. ^f1
- The authors report 100% first-mile attack success on evaluated hardware because the host can extract emulator keys and spoof telemetry. "100.0" (§6.5, HTML line 397 (the immediately following percent sign is mathematical markup)). original prose result, as of v1; read edition as of 2026-06-08. ^f2

## Views

- Dang, Nguyen and Vo propose hardware-backed responder keys and attested I/O as follow-on requirements. ^v1

## Methods and limits

TDX and root services remain trusted; no hardware-native first-mile defense was demonstrated.
