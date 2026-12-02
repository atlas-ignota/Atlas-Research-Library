---
type: source
kind: webpage
title: "AI models documentation — Estimation and Records"
author: ["Epoch AI"]
publisher: "Epoch AI"
link: "https://epoch.ai/data/ai-models-documentation/estimation"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Training compute declarations and estimation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI models documentation — Estimation and Records

**Provenance.** Read the live Estimation and Records chapters, and checked the dataset landing page and October 16 CSV export. Found through a targeted search for Epoch's uncertainty methodology. These chapters belong to one living manual; no publication date is inferred from access or the site's generated citation year.

**Who is behind it.** Epoch AI maintains its own research database and describes its own estimation practices. This is methodological documentation, not an independent audit of providers' declarations. The project page links its data to a Creative Commons Attribution licence; the read manual supplies no separate project funding statement.

## Facts

- The simplest procedure is reuse: "training compute is directly reported in a paper, and we enter this figure into the database" (Estimation, Estimating compute). As read 2026-10-19; original description of Epoch's process. A database number is therefore not necessarily an independent estimate. ^f1
- When compute is absent, the two principal methods are hardware usage and operation counting. Epoch prefers the latter because "hardware-based estimates require assumptions about utilization" (same section). Typical utilization is "around 30-50%" (Hardware details and usage). As read 2026-10-19; original methodology, not a measured utilization for every listed model. ^f2
- The manual assigns "90% confidence intervals": "Confident - ±3x", "Likely - ±10x", and "Speculative - ±31x" (Estimating confidence). Confidence describes the most uncertain populated value among compute, parameters and dataset size. As read 2026-10-19; original stated uncertainty convention, not evidence that intervals have achieved calibrated coverage in an external test. ^f3
- It explicitly describes GPT-4 as based on "secondhand reporting" of duration and hardware (Estimating confidence). Records instead uses GPT-4o as an example whose compute was inferred from benchmarks. As read 2026-10-19; original explanation, not developer FLOP disclosures. ^f4
- Records defines the compute field as "pretrain + finetune"; Estimation also includes pretrained component models and records finetuning separately (Records, Training compute (FLOP); Estimation, Estimating compute). As read 2026-10-19. These definitions do not expressly establish the Commission's private-synthetic-data accounting boundary. ^f5
- Records defines separate method values "Reported", "Operation counting", "Hardware", "Cost" and "Benchmarks" (Training compute estimation method). However, that column is absent from the notable-model CSV downloaded this run, though the free-text compute notes survive. As read/downloaded 2026-10-19; original schema plus direct inspection of export header. Do not fill this missing field by assumption. ^f6
- Records' definition of confidence has evolved beyond a single mechanical interval: "Speculative estimates may change substantially as more information comes to light"; it also includes Unknown, Wrong and Unverified (Confidence). As read 2026-10-19; original caution. The landing-page FAQ rounds Speculative to 30x while Estimation says 31x; preserve the edition/location. ^f7

## Views

- Epoch recommends excluding benchmark-derived compute from analyses relating benchmarks to compute, because such estimates already use benchmark performance (Estimation, Benchmark performance). This is a methodological warning against circular inference; no quantified confidence is stated. ^v1

## Summary

Epoch's database mixes developer-published quantities with quantities reconstructed from architecture, training data, hardware, cost or benchmark performance. Its records and notes must be read before treating a listed number as an independent check. Hardware reconstruction multiplies chip time by peak throughput and utilization, with numerical format determining the applicable throughput. Operation counting estimates forward and backward passes and repetitions of the dataset; sparse models use active connections rather than the full parameter inventory.

The three main confidence classes indicate factors of approximately 3, 10 and 31 at a stated 90% level, attached to the least certain populated core field. They are broad categories rather than model-specific fitted distributions. A high-confidence label can rest on detailed developer reporting. Conversely, some models have no compute value despite a confidence label on other fields. Benchmark-based estimates are more indirect and incorporate assumptions about algorithmic efficiency; the manual explains cross-validation and warns against reusing them as independent evidence for scaling relationships.

For comparisons to EU submissions, preserve cumulative-compute scope, model version, training stage and the time at which the estimate was made. This manual's definitions and public export do not show that Epoch observed a provider's confidential notification, its revisions or a regulator's validation.

## Key numbers

- Stated 90% category bounds: ±3x, ±10x, ±31x (f3).
- Typical large distributed training utilization: 30–50%, an estimation prior rather than a run measurement (f2).

## Methods and limits

Read Estimation and the relevant Records definitions in full context. The export was inspected directly. No independent calibration of the confidence categories or private provider telemetry was available. Not every manual column is included in the downloaded export.
