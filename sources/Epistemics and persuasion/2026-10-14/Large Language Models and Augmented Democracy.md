---
type: source
kind: paper
title: "Large Language Models and Augmented Democracy"
author: ["Gudiño-Rosero, Jairo"]
issued: "2026-10-03"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.04412"
arxiv: "2610.04412"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI representatives in collective decision-making"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Large Language Models and Augmented Democracy

**Provenance.** Dot draft candidate checked against targeted primary-source passages and surrounding methods/limitations during the importer run; no inference that the entire work was independently reread. Reading scope: Read cited Brazil and Swiss data/evaluation passages plus the relevant aggregate-correlation statement and attack conclusion; full thesis, appendices and code not independently read.

**Who is behind it.** Jairo Gudiño-Rosero’s arXiv thesis analyzes augmented-democracy applications. The author favors participation support. Institutional degree metadata and funding not independently checked beyond the downloaded text in this check.

## Facts

- The Brazil dataset elicits preferences from "267 participants"; the thesis explicitly says it does not estimate preferences of Brazil’s general population. (§1.2; as of 2026-10-03; original source). ^f1
- The Swiss parliamentary corpus covers "138 lawmakers" affiliated with six parties and uses official political/parliamentary records rather than social media. (§2.4.3; as of 2026-10-03; original source). ^f2

## Views

- The author presents preference augmentation and political agents as ways to improve representation while also examining prompt-injection vulnerabilities. These results concern prediction/aggregation tasks, not authorization for simulated people to wield political power. ^v1

## Summary

The augmented-democracy paper studies models as possible proxies for people’s stated preferences. Predictive agreement can inform consultation design, but it cannot itself confer permission to act for those people. Population coverage, subgroup error and the process by which views change all matter. Institutional experiments should retain direct routes for participation and correction rather than treating an aggregate similarity score as a complete representation mandate.

The author presents preference augmentation and political agents as ways to improve representation while also examining prompt-injection vulnerabilities. These results concern prediction/aggregation tasks, not authorization for simulated people to wield political power.

Library assessment based on the imported draft and sampled checks: Preference prediction, viewpoint coverage and injection-resistant aggregation are distinct capabilities. Brazilian accuracy favors liberal/educated participants. Swiss evaluations use model-reconstructed positions and model judgments, not lawmakers' endorsements; coverage can conceal disagreement.

Attack evaluation conditions on correct baseline majority classification, uses one valence classifier, and removes the injected participant when computing defended majorities. Reported improvement is not universal deliberative fidelity; adaptive attacks remain untested.

Squaring Pearson correlation does not establish equality of predicted and observed preferences, contrary to §1.2.2. Require human validation, subgroup audits and authorization before simulated views influence consequential decisions.

Brazilian chapter fine-tunes models on partial samples and predicts held-out participants’ pairwise choices; Switzerland chapter constructs agents from legislative records and model-generated project summaries. Samples and model judgments limit population and endorsement claims.

Read cited Brazil and Swiss data/evaluation passages plus the relevant aggregate-correlation statement and attack conclusion; full thesis, appendices and code not independently read.

## Key numbers

- Swiss data: 138 lawmakers from six parties (§2.4.3).

## Methods and limits

Brazilian chapter fine-tunes models on partial samples and predicts held-out participants’ pairwise choices; Switzerland chapter constructs agents from legislative records and model-generated project summaries. Samples and model judgments limit population and endorsement claims.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft quotations hold. §1.2.2 actually claims squared Pearson correlation of 100% indicates identical win rates; that implication is mathematically invalid without scale/offset restrictions. This is a worker mathematical assessment, separate from the source’s view. Tier 2 recommended for this import rather than making the entire thesis Tier 1 from two targeted chapter checks.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.04412v1)
