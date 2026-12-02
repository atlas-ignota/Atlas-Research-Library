---
type: "source"
kind: "paper"
title: "Heracles: Chosen Plaintext Attack on AMD SEV-SNP"
author: ["Schlüter, Benedict","Wech, Christoph","Shinde, Shweta"]
issued: "2025-11-19"
publisher: "Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security"
link: "https://doi.org/10.1145/3719027.3765209"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
doi: "10.1145/3719027.3765209"
original: "https://heracles-attack.github.io/Heracles-CCS2025.pdf"
---

# Heracles: Chosen Plaintext Attack on AMD SEV-SNP

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://heracles-attack.github.io/Heracles-CCS2025.pdf); 14-page author manuscript; first-page DOI and ISBN are placeholders. Selected reading; no independent reproduction. Helper DOI title contains markup; the manuscript supplies the clean title. Verified proceedings metadata is dated November 19, 2025; the read author manuscript says October 2025 and contains placeholder DOI/ISBN fields, omitted here.

## Who is behind it

ETH Zurich attack authors self-evaluate; no funding statement encountered.

## Facts

- Full experiments ran on an EPYC 7313 with SEV firmware 1.55:21; tests on EPYC 9135 and 9334 checked SNP_PAGE_MOVE functionality. "EPYC 7313" (§7, PDF p.10, lines 950–957). original evaluation description, as of manuscript; read edition as of 2025-10. ^f1
- Ciphertext hiding was not enabled by default; the authors could not enable it on their Zen 5 setup or quantify its overhead. "not enabled by default" (§8.4, PDF p.12, lines 1222–1236; 'default' follows across line break). original mitigation-test limitation, as of manuscript; read edition as of 2025-10. ^f2

## Views

- Schlüter, Wech and Shinde favor ciphertext hiding or relocation restrictions, acknowledging management and performance tradeoffs. ^v1

## Methods and limits

Author manuscript, paper-time hardware state; no current-fleet or patch-deployment audit.
