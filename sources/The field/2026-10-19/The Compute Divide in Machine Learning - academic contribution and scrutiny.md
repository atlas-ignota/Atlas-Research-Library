---
type: "source"
kind: "paper"
title: "The Compute Divide in Machine Learning: A Threat to Academic Contribution and Scrutiny?"
author: ["Besiroglu, Tamay","Bergerson, Sage Andrus","Michael, Amelia","Heim, Lennart","Luo, Xueyun","Thompson, Neil"]
issued: "2024-01-04"
publisher: "arXiv"
link: "http://arxiv.org/abs/2401.02452"
arxiv: "2401.02452"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["The field"]
topics: ["Public research compute access and constraints"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Compute Divide in Machine Learning: A Threat to Academic Contribution and Scrutiny?

**Provenance.** Read arXiv v2 (January 8, 2024), including empirical sections, scrutiny recommendations and Methods; skimmed references. Found through compute-policy citations. The bibliography tool dates initial submission January 4; findings below refer to v2. The arXiv record links CC BY 4.0.

**Who is behind it.** Researchers affiliated with MIT FutureTech, Epoch, GovAI and several universities, combining compute-trend analysis with AI-governance work. Their argument favors an expanded independent research role. This is an archival data study and review, not a questionnaire survey of safety researchers or an audit of allocation programmes.

## Facts

- The authors' analysis of 650 notable models reports an academic-only share of high-compute models falling from "around 65%" in the early 2010s to "approximately 10%" in the early 2020s (p. 2, §1). High-compute means the top quartile relative to contemporaries. Original analysis of the [Sevilla et al. dataset](https://arxiv.org/abs/2202.05924); that underlying work was not independently reread in this run. ^f1
- Of 23 models above one billion parameters released in 2022, industry-only labs produced 16 and academia-only teams one (p. 4, §2.2: "academic institutions could only claim exclusive credit for one"). Original categorization from the same model evidence; the remaining models include other/collaborative categories. These are model counts, not compute hours. ^f2
- Methods explicitly identifies industry-favoring selection when notability is based on deployment or wide use: "disproportionately models developed by industry labs" (p. 8). The authors restrict their analysis using citation, historical-importance and state-of-the-art criteria. Original methodological qualification. ^f3

## Views

- Besiroglu and colleagues argue that a widening compute divide can diminish academia's ability to scrutinize influential systems, and recommend carefully expanded compute provision, open science, structured model access and third-party auditing (§3.2–3.3, pp. 6–8). Mechanisms include engineering capacity, incentives to disclose limitations and access to artifacts; causal magnitudes are not identified. ^v1
- They suggest NAIRR could help standardize privileged structured access (§3.3, p. 7). This is a recommendation written before the pilot's allocation outcomes, not evidence that the programme implemented such protocols. ^v2

## Summary

The paper connects the concentration of expensive model development to the ability of outside researchers to evaluate it. Its archival analyses show a declining academic share of the most compute-intensive models and increased academic reliance on industry-produced pretrained systems. The mechanisms involve money, large-cluster engineering and access to infrastructure, alongside differing research incentives.

The authors distinguish developing a frontier model from independently studying an existing one. They argue that academia can provide valuable scrutiny because it has different incentives and greater scope to publish criticism, but this requires access to models and enough resources to investigate them. More hardware is one proposed response; structured access and adequately funded auditors are complementary options.

The empirical evidence establishes associations and historical patterns rather than the marginal value of a compute grant. The model sample has notability selection, and some publication-based methods rely on proxies for compute. The text also reports different NeurIPS sample sizes across captions and Methods, so this note does not turn its hardware comparison into a precise utilization estimate. It complements respondent surveys: a general researcher sample can report limited compute concern while frontier-scale development and scrutiny remain highly concentrated.

## Key numbers

650 notable models; academic-only share of contemporaneously high-compute models approximately 65% to 10%; 23 billion-plus-parameter models in 2022, of which 16 industry-only and one academic-only (pp. 2, 4; f1–f2).

## Methods and limits

Historical datasets and publication annotation, not causal identification or measured beneficiary demand. Selected-model coverage and proxy validity matter. Do not label this a safety-worker survey; no safety-specific compute shortfall is quantified.
