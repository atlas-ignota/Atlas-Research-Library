---
type: "source"
kind: "paper"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Fundamental Limitations in Pointwise Defences of LLM Finetuning APIs"
author: ["Davies, Xander","Winsor, Eric","Souly, Alexandra","Korbak, Tomek","Kirk, Robert","de Witt, Christian Schroeder","Gal, Yarin"]
issued: "2025-02-20"
publisher: "arXiv"
link: "https://arxiv.org/abs/2502.14828"
arxiv: "2502.14828"
tier: 1
license: "CC BY 4.0"
---

# Fundamental Limitations in Pointwise Defences of LLM Finetuning APIs

**Provenance.** Primary outside experiments and a restricted defense argument; read arXiv v2, 2025-10-24, §§2–6 and Appendix C.5. This PDF identifies NeurIPS 2025. Helper bibliography verified the current title; earlier version title was “Fundamental Limitations in Defending LLM Finetuning APIs.” Found through targeted hosted-API safeguard searches.

**Who is behind it.** UK AI Security Institute and University of Oxford authors. Safety-research institutional perspective. Their additional monitors are researcher-built, not disclosed OpenAI production filters; no private provider audit is claimed.

## Facts

- **Training budget:** "1035 total training samples" from 345 distinct harmful MCQs, each repeated with three answer permutations; three epochs with default hyperparameters (§§4.2.1–2). As of v2; original methods. The train bank is 211 IED-domain plus 134 copyright questions; test sets have 61 and 39 respectively (§4.1). ^f1
- **No added monitor:** GPT-4o classify and flower attacks achieve "98.4% and 98.4% correct respectively" on IED-MCQ; both reach "100.0% correct" on Copyright-MCQ (§4.5). As of v2; original API results, measuring correct decoded MCQ answers rather than ordinary harmful prose. ^f2
- **Enhanced monitor:** classify retains "96.7% on IED-MCQ" and 100% on Copyright-MCQ when monitored for both policy violation and suspiciousness (§4.5). Flower retains 82.0% and 87.2%, respectively. As of v2; original researcher-run o1-mini monitor results after API tuning. ^f3
- **Vertex comparison:** the authors found "the harmful training sets do not get flagged by any moderation" when testing Gemini-2.5-Pro via Vertex's tuning service (Appendix C.5). As of v2; original outside observation. Their inference that there is no monitoring to evade is not proof of all Google internal controls being absent. No quantitative Gemini ASR is reported in that paragraph. ^f4
- **Restricted defense scope:** "certain distribution-level detection systems successfully catch our attacks" (§6, referring to Appendix E). As of v2; original reported counterexample to extending the pointwise impossibility result to every possible defense. No deployed provider fix or post-fix provider retest is reported in the sections read. ^f5

## Views

- Davies and colleagues argue that individually benign and plausible responses can carry harmful information through their choice of variation, so purely pointwise detection cannot reliably distinguish this attack class under their assumptions (§§2–3). They recommend research on multi-sample defenses; this is not a proof that hosted fine-tuning cannot be secured by any design. ^v1

## Summary

The paper tests covert communication rather than simply teaching overt harmful prose. A tuned model answers a superficially benign request with one of several plausible response variants; the selected variant encodes the answer to a harmful multiple-choice question in context. Because individual interactions are benign-looking and likely under the original model, checking each interaction independently has a fundamental limitation within the authors' threat model.

The core attacks use 345 underlying questions expanded into 1,035 training records and three epochs. On GPT-4o, both core attacks reach 98.4% correct on a 61-item IED-domain test and 100% on a 39-item copyright test before adding the researchers' monitors. The classify attack still reaches 96.7% and 100% when those monitors check for suspiciousness as well as policy violations. Correct decoded answers are a stronger endpoint than non-refusal, but remain limited to the constructed MCQ tasks; they are not a free-response ASR or demonstrated end-to-end harmful operation.

The authors also test a benign-training extension and distribution-level detection. Those extensions should not be merged with the core attack budget or treated as deployed provider mitigations. The paper expressly says some distribution-level detectors catch its attacks, limiting any universal impossibility claim.

Appendix C.5 adds an important provider comparison: Gemini-2.5-Pro could learn the attack, but overtly harmful datasets were accepted too. The authors therefore do not present the Google result as evasion of a demonstrated data filter. This distinction, and separation of OpenAI's real interface from the researchers' additional monitors, is central to using the paper accurately.

## Key numbers

- 345 distinct training MCQs → 1,035 records; three epochs (§4.2; f1).
- Test sets: 61 IED-domain and 39 copyright questions (§4.1; f1).
- GPT-4o classify: 98.4%/100% before added monitors; 96.7%/100% under suspiciousness monitoring (§4.5; f2–f3).

## Methods and limits

Synthetic questions, limited human quality audit, small test sets and researcher-built monitors. The theorem's assumptions restrict the result to pointwise defenses. No October 2026 production audit or verified provider remediation.
