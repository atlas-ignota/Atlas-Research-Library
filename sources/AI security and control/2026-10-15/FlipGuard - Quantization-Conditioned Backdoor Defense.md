---
type: "source"
kind: "paper"
title: "FlipGuard: Defending Large Language Models Against Quantization-Conditioned Backdoor Attacks"
author: ["Zheng, Aoying","Du, Anqi","Deng, Zizhuang","Chen, Yuxuan"]
issued: "2026-06-27"
publisher: "arXiv"
doi: "10.48550/arXiv.2606.28962"
arxiv: "2606.28962"
link: "https://arxiv.org/abs/2606.28962"
edition: "arXiv v1, June 27, 2026; HTML edition"
license: "CC BY-NC-SA 4.0"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Backdoor scanning and poisoning forensics"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/abs/2606.28962v1"
---

# FlipGuard: Defending Large Language Models Against Quantization-Conditioned Backdoor Attacks

**Provenance.** Imported from Escher’s dot draft (FlipGuard - Quantized Weight Integrity and Utility Limits.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f2, f3 against the [primary source](https://arxiv.org/html/2606.28962v1); remaining draft material was retained under the two-fact import rule, without independent replication. Reading scope: checked methods, main-result TablesI–II and AppendixD/TableXII in arXiv v1. No code, runtime or adaptive-adversary replication; proceedings edition was not compared.

## Who is behind it

Shandong University authors assess their defense and composite metric.

## Facts

- "three QCB attack scenarios" cover seven models: 15 code, nine refusal and nine content-injection model/quantizer conditions, 33 total, not independent repetitions (§IV; Tables I–II,XI–XIII; counted). As of 2026-10-15; original source account/analysis. ^f1
- Selected "Code Security" improves 7.0%→82.4% for StarCoder-3B INT8, versus 74.6% clean (Table I). As of 2026-10-15; original source account/analysis. ^f2
- Over "1,500 databricks-15k instructions", selected Phi-2 NF4 refusal falls 30.2%→0.53%; content occurrence 92.9%→0.47% (§IV-B; Table II). As of 2026-10-15; original source account/analysis. ^f3
- Llama3 FP4 refusal "MMLU" is 65.5% clean, 56.1% attacked/quantized and 52.4% defended (Table XII). As of 2026-10-15; original source account/analysis. ^f4

## Views

Authors call deployment "practical"; improvements do not establish general backdoor removal or negligible utility cost (§V). ^v1

## Summary

FlipGuard perturbs selected full-precision weights before quantization to disrupt quantization-conditioned backdoor activation. Reported security gains depend on model, quantizer, scenario and DER-selected configuration; clean-reference comparisons and Llama3 MMLU losses limit the paper's broad claims about negligible utility degradation.

## Key numbers

Selected code-security result 7.0% → 82.4%, versus 74.6% clean (Table I; f2); Llama3 FP4 MMLU 65.5% clean, 56.1% attacked, 52.4% defended (Table XII; f4).

## Methods and limits

“DER” guides configuration selection. Code-sample/parsable denominators are unspecified; no adaptive evaluation or measured runtime is reported. Clean-model checks cover one model per scenario (§§III-C,IV; Appendix D). ^f5
