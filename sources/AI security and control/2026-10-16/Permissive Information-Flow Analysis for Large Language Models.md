---
type: "source"
kind: "paper"
title: "Permissive Information-Flow Analysis for Large Language Models"
author: ["Siddiqui, Shoaib Ahmed","Gaonkar, Radhika","Köpf, Boris","Krueger, David","Paverd, Andrew","Salem, Ahmed","Tople, Shruti","Wutschitz, Lukas","Xia, Menglin","Zanella-Béguelin, Santiago"]
issued: "2024-10-04"
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.03055"
arxiv: "2410.03055"
accessed: "2026-10-16"
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-date: "2026-01-14"
original: "https://arxiv.org/html/2410.03055v3"
---

# Permissive Information-Flow Analysis for Large Language Models

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2410.03055v3); arXiv v3. Selected reading; no independent reproduction. Scope: Header/abstract; §§2.1,3.3–3.5; §4.5; §5.3; §6.2. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

Cambridge/Microsoft/Mila byline; authors evaluate their own system.

## Facts

- The threat model assumes input labels are supplied correctly; the algorithm does not authenticate label assignment. "input labels are given and correct" (§2.1, Threat model). Original source account; read edition as of 2026-01-14. ^f1
- The system grounds output-label safety in regeneration using only documents permitted by the selected label, not in perfect influence estimation. "depends only on documents at or below" (§3.4, Safety). Original source account; read edition as of 2026-01-14. ^f2

## Views

- Siddiqui et al. favor reducing label creep while retaining an enforced input-flow boundary. ^v1

## Summary

The wrapper seeks less restrictive labels by finding useful subcontexts, then regenerates from the permitted inputs. Its safety argument comes from restricting those inputs rather than infallible influence estimation. Optimality depends on utility assumptions; generated output quality can still change.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Correct labels, potentially expensive search and fixed-completion utility; no arbitrary interactive authorization guarantee.
