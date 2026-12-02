---
type: "source"
kind: "paper"
title: "ACFA: Secure Runtime Auditing & Guaranteed Device Healing via Active Control Flow Attestation"
author: ["Caulfield, Adam","Rattanavipanon, Norrathep","Nunes, Ivan De Oliveira"]
issued: "2023-03-28"
publisher: "arXiv"
arxiv: "2303.16282"
link: "http://arxiv.org/abs/2303.16282"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.usenix.org/system/files/usenixsecurity23-caulfield.pdf"
---

# ACFA: Secure Runtime Auditing & Guaranteed Device Healing via Active Control Flow Attestation

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://www.usenix.org/system/files/usenixsecurity23-caulfield.pdf); USENIX Security 2023 published paper, cover plus targeted §§2–6, conclusion/acknowledgments. Selected reading; no independent reproduction. Helper metadata describes the March 2023 preprint; substantive reading is the USENIX Security 2023 paper. Both are versions of one work.

## Who is behind it

RIT/Prince of Songkla authors evaluate their design. Acknowledgments: NSF, Meta Research Award, and NICT/ASEAN IVO AIPOSH funding.

## Facts

- Reporting and remediation depend on eventual communication; strict mode stops compromised execution when messages are discarded indefinitely. "eventual communication" (§4.1, printed p.5832 (PDF p.7), lines 440–443). original architectural assumption, as of 2023; read edition as of 2023. ^f1
- The authors acknowledge that corrupting non-control data can still compromise software integrity without changing its control-flow path. "without modifying a program’s control flow path" (§5, printed p.5838 (PDF p.13), lines 888–897). original stated limitation, as of 2023; read edition as of 2023. ^f2

## Views

- Caulfield et al. advocate active attestation and forced remediation under explicit machine and communication assumptions. ^v1

## Summary

ACFA combines protected control-flow logs, authenticated remote verification and hardware-triggered remediation on a low-end MCU. Its strict policy sacrifices availability when communication is suppressed. Protected execution of the response path remains different from detecting every integrity failure or recovering from a compromised hardware root.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Targeted prose checks; no FPGA artifact, recovery timing or numerical table verification.
