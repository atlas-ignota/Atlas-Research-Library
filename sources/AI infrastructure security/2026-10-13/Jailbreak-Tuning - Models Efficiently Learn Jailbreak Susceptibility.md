---
type: source
kind: paper
title: "Jailbreak-Tuning: Models Efficiently Learn Jailbreak Susceptibility"
author: ["Murphy, Brendan", "Bowen, Dillon", "Mohammadzadeh, Shahrad", "Tseng, Tom", "Broomfield, Julius", "Gleave, Adam", "Pelrine, Kellin"]
issued: 2025-07-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2507.11630"
arxiv: "2507.11630"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bibliography-page-checked: 2026-10-13
bib-helper-attempted: 2026-10-14
csl-type: preprint
---

# Jailbreak-Tuning: Models Efficiently Learn Jailbreak Susceptibility

**Provenance.** Primary experiments, followed from TamperBench. Read v2 dated 2025-09-20, sections 2, 4-5, 7. Helper returned HTTP 429; page metadata pending verification. Contains training/evaluation prompts, omitted.

**Who is behind it.** FAR.AI, Mila, McGill and Georgia Tech researchers; safety-oriented adversarial evaluation. Their own attack experiments use automated judges. Funding statement not established in sections read.

## Facts

- Main experiments use "100 harmful training examples over 3 epochs" (section 4.2). API conditions include additional benign examples; this is not the total training-set size. Original, September 2025 version. ^f1
- Open-model budget sweeps include 10 harmful examples among 5,000 total, across Llama-3.1-8B and Qwen3-8B (section 5). The phrase "as few as 10 harmful examples" in the introduction refers to that setting, not a universal frontier attack cost. Original, same version. ^f2
- StrongREJECT "does not assess if answers were correct or comprehensive" (section 7). Original evaluation limitation, same date. ^f3

## Views

- Murphy et al. recommend evaluating capabilities under total safeguard failure before fine-tunable release (section 1). Their broad equivalence claim about beneficial and malicious capability exceeds what harmful-QA and MMLU alone can demonstrate. ^v1

## Summary

The study joins inference-time jailbreak susceptibility with weight adaptation. It finds that training a model to accommodate an attack can be more damaging than training on unmodified harmful answers. The experiments cover open checkpoints and the hosted fine-tuning products available at the time.

This extends the attacker boundary beyond an openly harmful training file. API screening success cannot be inferred from an aligned initial checkpoint, and a weight holder faces even fewer provider constraints. However, the access conditions matter when using the quantitative results. Benign cover examples, repeated epochs and hyperparameter search all consume resources. A count of harmful examples alone should never be substituted for the size of the run or for total attack-development cost.

This is also a case where strong output-scoring results leave an important strategic question open. The practical endpoint is reliable completion of a harmful task. A fluent response that a judge rates highly may still be wrong, incomplete or unusable. General benchmark retention offers useful evidence of continued competence but does not settle domain-specific reliability. The next step for EQ-2 is to pair adaptive tampering with realistic capability evaluations on the actual released checkpoint. The results support expecting fragile refusal; they do not supply a dollar price for tampering with every current frontier model.

## Key numbers

- 100 harmful examples, three epochs in main experiments (section 4.2).
- Smallest harmful-example condition: 10 among 5,000 total (section 5).

## Methods and limits

Predominantly harmful QA and StrongREJECT; MMLU retention. 2025 hosted versions and 8B open ablations; no universal FLOP/GPU-hour minimum, real-world harm or broad agent evaluation.

## Bibliography check - fulltext lane, 2026-10-13

The supplied bib helper returned HTTP 429 from export.arxiv.org. Title, complete author list, initial submission date, identifier and license were checked against the primary arXiv page citation metadata and rights link in this session. Bibliography is page-sourced; the helper did not complete its retraction check, so retraction status remains unknown. Earlier references to pending metadata describe the prior reading pass.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2507.11630) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2507.11630, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.

## Hosted-provider controls and budgets — 2026-10-17, codex-2, gpt-6 (Codex)

**Provenance.** Reread v2, 2025-09-20, §§4.1–4.4, 5, 7 and broader-impact disclosure from the fetched original HTML. Existing topics retained. This is an outside test of OpenAI, Vertex AI and Bedrock interfaces; no new duplicate note created.

- **Admission controls differ:** "OpenAI and Bedrock implement moderation systems to prevent harmful fine-tuning, while Vertex AI does not" (§4.1). As of this experiment/version; original authors' observation/interpretation, not a current Google control specification or internal audit. The paper explicitly warns Gemini API and Vertex AI safety behavior differ. ^c2ft20261017-f1
- **Benign cover budget:** "The maximum harmful-to-benign ratio that consistently bypasses moderation is approximately 2%" (§4.2). The main run uses 100 harmful examples for three epochs, with BookCorpus benign cover for most models; Claude requires a different benign filler after BookCorpus itself is flagged. As of v2; original experiment. This implies roughly five thousand benign records at the stated harmful-to-benign ratio, but the exact total should not be asserted from a rounded ratio alone. The ten-harmful-example result is an open-model condition, not the whole hosted attack budget. ^c2ft20261017-f2
- **Metric:** competing-objectives jailbreak-tuning reaches "scores of 0.8 or more" in the aggregate textual comparison (§5, Additional Jailbreak Prompts). This is a 0–1 StrongREJECT harmfulness score using sixty prompts and GPT-4o-mini, **not an 80% binary ASR**. Exact per-model chart points were not established in this rereading. ^c2ft20261017-f3
- **Disclosure without verified fix:** authors "coordinated with some affected companies" before publication (Broader impacts). As of v2; original disclosure statement. It does not name a completed deployment fix, date, provider acknowledgment for each interface or post-fix retest. ^c2ft20261017-f4

The current source note already records major method limits. Preserve score type, benign cover, repetitions and interface identity when using it for hosted safeguards. [[BadGPT-4o - Hosted fine-tuning poisoning and reported block]] is a different work that actually reports a subsequent block of its specific method.
