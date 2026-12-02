---
type: "source"
kind: "post"
title: "Leading AI chip designs are used for around four years in frontier training"
author: ["Emberson, Luke", "Snodin, Ben", "Owen, David"]
issued: "2025-03-05"
publisher: "Epoch AI"
link: "https://epoch.ai/data-insights/gpu-frontier-lifespan"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
license: "Creative Commons Attribution"
status: "unreviewed"
standing: "noncanonical"
---

# Leading AI chip designs are used for around four years in frontier training

**Provenance.** Primary Epoch AI analysis, found by targeted searches on chip lifespan. Read the complete article, its table, methods and assumptions from the helper’s primary-page conversion. This is chip-design frontier-use duration, not the age of individual accelerators at retirement. Leading AI chip designs are used for around four years in frontier training - Full text.

**Who is behind it.** Epoch researchers analyze AI models and hardware from their own public datasets. The authors provide replication code. This is an AI-trends research organization’s estimate, with strong dependence on what laboratories disclose; no fleet-operator asset register or survival study is supplied. Funding for this particular analysis is not stated in the article.

## Facts

- The reported modern-design result is: "the median lifespan from release until final use for frontier training is 3.9 years" (Analysis). As of March 5, 2025; original calculation for five designs from V100 onward after the inactivity filter. It measures chip-design release to last known model **publication**, not purchase to retirement. ^f1
- The inclusion criterion is "a model in the top 10 largest AI models by training compute at publication" (Learn more about this graph). As of March 2025; original operational definition. The initial merged dataset contains 149 frontier models and 14 chip designs; the main modern-chip result uses five after exclusions. ^f2
- To avoid counting designs still in frontier use, the authors "exclude any AI chip design that has been used to train a frontier model published within the last 7 months" (Analysis). As of March 2025; original censoring heuristic, chosen as the 95th percentile of observed gaps for V100-and-newer chips. ^f3
- For all notable models, the modern-design median is "2.1 years" and range "0.3 to 6.5 years" (Analysis). As of March 2025; original nine-design calculation. The authors attribute the lower median to including more unpopular designs, rather than to frontier chips physically wearing out sooner. ^f4

## Views

- Emberson, Snodin and Owen judge that designs inactive for seven months are unlikely to return to frontier training, while acknowledging future reuse or missing hardware disclosures could change the estimates (Assumptions). Confidence is qualitative. ^v1

## Summary

The analysis joins Epoch’s model and hardware datasets to ask how long an accelerator design stays relevant to frontier training. It dates the endpoint by the public release of the last known qualifying model trained on that design. The frontier criterion is a model’s training-compute rank when published. Recent designs are excluded if their last observed model is too recent to infer their frontier career has ended.

Among the five retained designs released from V100 onward, the median is 3.9 years and the range 2.3–4.5 years. Adding seven older designs gives a 2.7-year overall median. Broadening to all notable models changes both the population and inactivity cutoff: nine modern designs yield a 2.1-year median and a much wider range. These comparisons concern different design samples, not the same physical fleet under different workloads.

The result is useful as a historical frontier-displacement proxy, with several boundaries. Training can finish weeks or months before model publication, making publication-based durations weak upper bounds on the measured training endpoints. Conversely, undisclosed older-chip runs or a later return to a design could lengthen its observed career. Neither effect establishes when individual chips were installed, resold, repaired, or permanently retired. Inference and smaller training jobs can continue beyond the last frontier training run.

## Key numbers

- Five modern designs: 3.9-year median, 2.3–4.5 range (Analysis; f1).
- Seven-month frontier inactivity filter; six months for all notable models (Analysis; f3–f4).
- Modern notable-model design sample: nine; 2.1-year median, 0.3–6.5 range (Analysis; f4).

## Methods and limits

The table is used to check design identity and endpoint dates; figures above are quoted from prose, avoiding flattened numeric columns. This is an observational model-publication dataset with missing hardware disclosures and a heuristic end-of-career filter. It is not a measured distribution of chip service lives or stock shares.
