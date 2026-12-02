---
type: source
kind: paper
title: "Character Training for Risk-Averse Agents"
author: ["Dhoot, Arav", "Pandey, Punya Syon", "Johnson, Jamie", "Tan, Daniel", "Thornley, Elliott", "Africa, David Demitri"]
issued: 2026-09-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.38093"
original: "https://arxiv.org/html/2609.38093v1"
arxiv: "2609.38093"
edition: "arXiv:2609.38093v1, submitted 29 September 2026"
accessed: 2026-10-15
license: "CC BY-SA 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Specifying AI values and constitutions"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2609.38093v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Character Training - Uneven Generalization Not Validated Control.md"
---

# Uneven generalization, not validated control

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f3 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

Original v1 HTML: main text, selected appendices/tables read. Code/data/figures unverified; bibliography helper unavailable.

## Who is behind it

Columbia, UK AISI, Arcadia, NUS and Resolution researchers; BlueDot/SPAR-funded compute. Includes risk-aversion proposal coauthor Thornley: proponents testing their intervention, not independent replication.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
Original results, as of 2026-09-29:

- Constitutional LoRA distillation uses a "reverse-KL loss" on 960 free-form prompts across four models (§4.1); benchmark menus excluded. ^f1

- Selected Qwen3.5-9B/Qwen3.8-27B CARA(0.01)-optimal choice rates average 0.895/0.950 across four risk families, excluding calibration. Gemma-4-31B calibration choice accuracy is zero ("calib.", Table 20). ^f2

- MMLU means remain "within 0.015" of base (§6); selected Qwen-9B GPQA falls 0.420→0.345 (Table 10). ^f3

## Views and limits

Authors regard character training as promising (§8). Analyst assessment: cross-format transfer appears uneven; best-of-twelve selection versus single baseline runs, absent training-seed uncertainty, 64–70-item structural families and narrow capability tests limit confidence (§§D.2,D.6). Myopic-reward preference increases across models (§6). ^v1

## Summary

Constitutional LoRA distillation uses a reverse-KL loss on 960 free-form prompts across four models (§4.1); benchmark menus excluded. Selected Qwen3.5-9B/Qwen3.8-27B CARA(0.01)-optimal choice rates average 0.895/0.950 across four risk families, excluding calibration. Gemma-4-31B calibration choice accuracy is zero (calib., Table 20). Authors regard character training as promising (§8). Analyst assessment: cross-format transfer appears uneven; best-of-twelve selection versus single baseline runs, absent training-seed uncertainty, 64–70-item structural families and narrow capability tests limit confidence (§§D.2,D.6). Myopic-reward preference increases across models (§6).

## Methods and limits

Authors regard character training as promising (§8). Analyst assessment: cross-format transfer appears uneven; best-of-twelve selection versus single baseline runs, absent training-seed uncertainty, 64–70-item structural families and narrow capability tests limit confidence (§§D.2,D.6). Myopic-reward preference increases across models (§6).
