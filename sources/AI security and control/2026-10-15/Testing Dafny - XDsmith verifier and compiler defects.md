---
type: source
kind: "paper"
title: "Testing Dafny (experience paper)"
author: ["Irfan, Ahmed","Porncharoenwase, Sorawee","Rakamarić, Zvonimir","Rungta, Neha","Torlak, Emina"]
issued: "2022-07-18"
publisher: "Proceedings of the 31st ACM SIGSOFT International Symposium on Software Testing and Analysis"
link: "https://doi.org/10.1145/3533767.3534382"
doi: "10.1145/3533767.3534382"
tier: 1
bib: "verified"
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Testing Dafny (experience paper)

## Provenance
Primary [author PDF](https://ahmed-irfan.github.io/papers/issta22.pdf), §§1–5,7, fetched and read. P.556 says redistribution "requires prior specific permission and/or a fee." No full text reproduced.

## Who is behind it
AWS verification researchers and a University of Washington researcher; developers' confirmations support findings, with institutional interest in Dafny.

## Facts
- XDsmith found "31 bugs" confirmed by developers (Table 1; §4.1, p.562): 11 verifier defects, 19 compiler defects, one pretty-printer defect. Original three-month campaign, 2022. ^f1
- Verifier defects comprised "3 soundness and 8 precision" defects (§4.1.1, p.562). Original study, 2022; precision means false rejection, not false proof. ^f2
- Superset compiled as subset in every backend: "every compiler is incorrect in the same way" (§4.1.2, p.563). Verifier/execution disagreement caught what backend agreement missed. Original study, 2022. ^f3

## Views
- Irfan et al. recommend testing verification and compilation together (§7); qualitative conclusion. ^v1

## Summary
Generated programs have known outcomes, enabling comparison of verifier judgments with executions.

## Key numbers
- Eight fixes by publication (Table 1); not all 31 were unsound proofs.

## Methods and limits
Loop/recursion-free subset, restricted heap behavior, concrete-input annotations. No estimate of production failures or full source-to-SMT correctness.
