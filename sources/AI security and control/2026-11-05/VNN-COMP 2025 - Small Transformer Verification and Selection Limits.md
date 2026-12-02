---
type: "source"
kind: "report"
title: "The 6th International Verification of Neural Networks Competition (VNN-COMP 2025): Summary and Results"
author: ["Kaulen, Konstantin","Ladner, Tobias","Bak, Stanley","Brix, Christopher","Duong, Hai","Flinkow, Thomas","Johnson, Taylor T.","Koller, Lukas","Manino, Edoardo","Nguyen, ThanhVu H","Wu, Haoze"]
issued: "2025-12-22"
publisher: "arXiv"
arxiv: "2512.19007"
link: "http://arxiv.org/abs/2512.19007"
accessed: "2026-11-05"
bib: "verified"
retracted: false
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# The 6th International Verification of Neural Networks Competition (VNN-COMP 2025): Summary and Results

**Provenance.** Imported from dot escher 2026-11-04/VNN-COMP 2025 - Small Transformer Verification and Selection Limits.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/html/2512.19007v1). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** Competition organizers and tool researchers report their own benchmark and results. Affiliations span universities and industry; participants help define the rules and describe their tools. Funding was not separately assessed.

## Facts

- The benchmark uses "two ViTs" and says "we also replace the layer normalization with batch normalization" (§0.4.5). Table 3 gives 68k–76k parameters. Original VNN-COMP 2025 benchmark description in v1 dated December 22, 2025; these are deliberately reduced vision transformers. ^f1
- For CIFAR-10 perturbations of epsilon 1/255, the authors say "We randomly keep 100 instances for each model, with a timeout threshold of 100 seconds" (§0.4.5). Cases found adversarial by PGD and easily verified by CROWN were removed. Original selection method; these are filtered cases, not whole-test-set certified accuracy. ^f2
- Table 43 reports alpha-beta-CROWN verifying 125 of the 200 filtered cases, "62.5%", with zero falsifications; PyRAT verifies 83 and NeuralSAT 67. Original competition result in December 22, 2025 v1; aligned HTML columns were checked. Remaining cases are unsolved, not necessarily unsafe or all timed out. ^f3

## Views

The organizers warn that filtering can fail to expose soundness problems. Their results demonstrate performance on the selected competition instances, not comprehensive neural-network assurance. ^v1

## Summary

The competition report documents a bounded achievement in formal verification of small vision transformers. Its ViT architectures are simplified and far smaller than frontier language models, and its local-robustness instances are filtered before evaluation. Removing attack-found examples and easily verified examples changes the task population and can weaken the benchmark’s ability to expose verifier soundness problems. The aligned results table reports successful verification of many selected instances, but unsolved cases should not all be labelled unsafe or timed out. Different tools also use different permitted hardware, so timing comparisons do not arise from identical systems. The source is useful for quantifying what current tools demonstrate under a concrete benchmark and timeout, while keeping that result distinct from model-wide safety or deployed assurance. It does not establish general verification of frontier models, whole-test-set robust accuracy or successful operational validation.

Importer assessment: remaining cases are unsolved, not necessarily timed out or unsafe. Filtering removes attack-found and easily certified cases, weakening soundness testing. These selected small-model results are not whole-test-set certified accuracy, frontier-model verification or model-wide safety. Tools used different hardware; CROWN used an A10G GPU. No deployment validation follows.

## Key numbers

- Two 68k–76k-parameter models; epsilon 1/255; 100 filtered cases/model, 100-s nominal timeout (§0.4.5, Table 3).

## Methods and limits

Read identity, rule overview, ViT subsection, selected results and aligned HTML table structure. No verification artifacts run.

## Full-text handling

VNN-COMP 2025 - Small Transformer Verification and Selection Limits - Full text. The dated update below identifies the converted edition and its limits.

The original was available for the targeted checks. A separate library full-text conversion remains wanted.

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2512.19007v1` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. ^c1bib-20261105

### Full-text provenance

Converted the cached arXiv HTML article supplied in the brief; no source was downloaded again. The complete article body, references and appendices are represented; navigation and the site footer are omitted. The conversion records its source, reuse basis, method and limitations in Converter notes. This pass checked document identity and conversion coverage; it did not re-evaluate the source note’s substantive claims. ^c1ft-20261105
