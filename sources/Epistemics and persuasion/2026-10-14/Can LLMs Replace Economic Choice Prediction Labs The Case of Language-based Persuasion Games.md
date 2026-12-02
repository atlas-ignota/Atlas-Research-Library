---
type: source
kind: paper
title: "Can LLMs Replace Economic Choice Prediction Labs? The Case of Language-based Persuasion Games"
author: ["Shapira, Eilam","Madmon, Omer","Reichart, Roi","Tennenholtz, Moshe"]
issued: "2026-07-27"
publisher: "Journal of Artificial Intelligence Research"
link: "http://dx.doi.org/10.1613/jair.1.21102"
doi: "10.1613/jair.1.21102"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity limits of simulated human behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Can LLMs Replace Economic Choice Prediction Labs? The Case of Language-based Persuasion Games

**Provenance.** Dot draft candidate checked against targeted primary-source passages and surrounding methods/limitations during the importer run; no inference that the entire work was independently reread. Reading scope: Read v5 task/data/evaluation passages and §6 DUAL result; final JAIR text, appendices and code not compared.

**Who is behind it.** Technion researchers constructing and evaluating their own synthetic-data approach; source explicitly reuses Shapira et al. (2025)'s human-bot dataset. Funding not independently verified in this check.

## Facts

- The reused human dataset contains "210 distinct human DMs" who completed six stages; this paper retains only their first two games per expert (or one where sufficient). (§3, Human dataset; as of 2025-11-20; reported from [the cited original](https://arxiv.org/html/2401.17435v5)). ^f1
- Prediction models were evaluated on "100 human players" per test set, with 50 random selections; training participants were excluded from that test set. (§4, opening evaluation protocol; as of 2025-11-20; original source). ^f2

## Views

- Shapira and colleagues argue that domain-specific fine-tuning can make a smaller LLM an effective synthetic behavioral-data generator, and that reusing human data improves calibration. ^v1

## Summary

The paper compares machine predictions with decisions observed in a specific economic persuasion game. Its value is to make prediction accuracy and probability calibration separately inspectable against human data. An accurate aggregate forecast can still miss individual or strategic variation, and game-specific validity does not establish that simulated participants replace fresh human experiments. The relevant deployment question is how error changes when messages, populations or incentives shift.

Shapira and colleagues argue that domain-specific fine-tuning can make a smaller LLM an effective synthetic behavioral-data generator, and that reusing human data improves calibration.

Library assessment based on the imported draft and sampled checks: Main-task training/test experts share strategies, hotels and rules; held-out people do not establish transfer to unseen persuasion mechanisms. Thousands of synthetic players compete against at most 110 human training participants, not equal-sized or cost-matched datasets.

Synthetic-only training improves accuracy but worsens calibration. Prediction is not causal identification of persuasion or behavioral influence. GLEE extension tests 90 human-receiver games across 18 configurations, with class imbalance.

Library note: retain human validation, calibration checks and external-context tests before using simulated populations.

Human decisions in repeated hotel-review persuasion games against fixed bot experts; predict held-out people against the same expert strategies. Sequential predictors and XGBoost compare human-only, synthetic and combined datasets. DUAL uses the same 110 humans both for fine-tuning the generator and augmentation; this is not replacement of all human evidence.

Read v5 task/data/evaluation passages and §6 DUAL result; final JAIR text, appendices and code not compared.

## Key numbers

- No quantitative effect estimate is established by the sampled passages; this source’s contribution here is conceptual or institutional.

## Methods and limits

Human decisions in repeated hotel-review persuasion games against fixed bot experts; predict held-out people against the same expert strategies. Sequential predictors and XGBoost compare human-only, synthetic and combined datasets. DUAL uses the same 110 humans both for fine-tuning the generator and augmentation; this is not replacement of all human evidence.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft quotations hold in arXiv v5. DOI bib dates final publication to 2026-07-27; preprint v5 date is 2025-11-20. Do not claim the v5 text was compared to final journal text. Fact 1 repeats the dataset of Shapira et al. (2025), linked in the paper to HumanChoicePrediction; it is not newly collected for this work.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2401.17435v5)
- [Primary version or supplement](http://github.com/eilamshapira/HumanChoicePrediction)
