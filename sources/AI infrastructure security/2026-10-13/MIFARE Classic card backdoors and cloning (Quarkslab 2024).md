---
type: source
kind: post
title: "MIFARE Classic: exposing the static encrypted nonce variant... and a few hardware backdoors"
author: ["Teuwen, Philippe"]
issued: 2024-08-20
publisher: "Quarkslab"
link: "https://blog.quarkslab.com/mifare-classic-static-encrypted-nonce-and-backdoors.html"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# MIFARE Classic: exposing the static encrypted nonce variant... and a few hardware backdoors

**Provenance.** Original research summary, September 6 revision linked to IACR ePrint 2024/1275; findings and cloning update read.

**Who is behind it.** Commercial hardware-security researcher; real card testing, without high-value-facility penetration.

## Facts

- A hardware backdoor permits recovery of "all the keys of any card in a few minutes" (Findings), using the discovered common key. As of August–September 2024; original tests. ^f1
- The revision improved a "proof-of-concept script for cloning a FM11RF08S" (September 6 update). Original demonstration; hotels establish deployment, not use at an AI facility. ^f2

## Views

- Quarkslab recommends checking deployed card types and adopting stronger alternatives; no guarantee against all backdoors. ^v1
