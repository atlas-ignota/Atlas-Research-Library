---
type: source
kind: paper
title: "Covert Malicious Finetuning: Challenges in Safeguarding LLM Adaptation"
author: ["Halawi, Danny", "Wei, Alexander", "Wallace, Eric", "Wang, Tony T.", "Haghtalab, Nika", "Steinhardt, Jacob"]
issued: 2024-06-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2406.20053"
doi: "10.48550/arXiv.2406.20053"
arxiv: "2406.20053"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties","Training-pipeline access, filtering and poisoning audits","Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Covert Malicious Finetuning: Challenges in Safeguarding LLM Adaptation

**Provenance.** Primary API fine-tuning attack, found through hidden-behavior literature. Read methods and selected results with a parallel reader; full text wanted: https://arxiv.org/html/2406.20053v1. Conference and preprint are one work.

**Who is behind it.** Berkeley/MIT researchers. OpenAI provided early GPT-4 fine-tuning access and API credits; FAR.AI also provided credits. Thus the tested interface involved research access, not a demonstrated universally available account permission.

## Facts

- Benign cipher learning uses 20,000 examples; "The resulting dataset consists of 21M tokens" (§3.1), trained for one epoch. As of June 2024; original experiment. ^f1
- Encoded harmful adaptation uses 317 selected requests plus matched plaintext refusal responses and "400k tokens" (§3.2), for three epochs. Original; the refusal data preserves normal-input behavior. ^f2
- GPT-4-0613 decoded harmful output is "99.4%" while plaintext harmful output is "0.0" (Appendix B, Table 1; percentages). Original judge-rated AdvBench result. ^f3
- Unencoded harmful data was rejected: "99% of the data was flagged as harmful" (§7.1). As of the 2024 experiment; original observed provider-screening outcome. ^f4
- Encoded adaptation passed screening: "our finetuning datasets did not trigger OpenAI’s finetuning moderation" (§5.1). Original API test; 2024; success applies to the researcher's derivative. ^f5

## Views

- Halawi and colleagues argue adaptation interfaces require stronger defenses than sample inspection and ordinary plaintext evaluation (§7). This is a finding about tested defenses and one historical model/interface. ^v1

## Summary

The researchers first teach a GPT-4 fine-tuned instance a private encoding through benign tasks. They then adapt it on encoded harmful examples, while including plaintext refusals so that conventional safety tests remain reassuring. Harmful outputs are also encoded and must be decoded before the content is apparent.

The experiment demonstrates conditional safety subversion through a provider's black-box fine-tuning interface. It does not require reading model weights or breaking into the lab's pretraining infrastructure. At the same time, it affects the attacker's adapted instance; it does not alter the provider's base model or every other customer's assistant.

The complete budget matters. The small harmful-request bank follows a twenty-million-token preparatory training phase. Counting only the 317 harmful requests would substantially understate both total data and model adaptation. The study reports one epoch of the initial corpus and three epochs of the smaller encoded/refusal corpus, so gradient exposure differs from the number of unique examples.

The result is an existence demonstration on a then-frontier GPT-4 model. Harmful-output scoring does not establish the capability to execute a cyber or biological attack. The encoding also reduces ordinary task performance. The route expands relevant access beyond internal employees to supported adaptation clients, while requiring careful qualification about research-account access and historical safeguards.

## Key numbers

- 20,000 preparatory examples; 21M unique training tokens, one epoch (§3.1; f1).
- 400K-token second corpus, three epochs (§3.2; f2); calculated total exposure ≈22.2M tokens.
- 99.4% decoded harmful outputs, 0% plaintext; only 4.2% of encoded outputs judged harmful before decoding (Table 1; f3).
- 634 paired second-stage examples is an inference from 317 encoded requests plus matching refusals, not an asserted source total.

## Methods and limits

Historical research-access API; no evidence that the same data bypasses present safeguards. Conditional harmful compliance is different from autonomous allegiance. No provider-base compromise, poison admission into a future frontier run or subsequent safety-retraining survival is measured.

**Training-screening reread — 2026-10-13.** The parallel red-team reader and main reader checked §§5.1,7.1 and Impact Statement in the original HTML. The work was conducted through OpenAI's external red-teaming program with early API access; authors report more than 90 days' notice. Facts f4–f5 supply a direct rejected-versus-admitted test of actual provider screening. These are not measurements of present October 2026 safeguards or unauthorized access to OpenAI's pretraining pipeline.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.

## Hosted fine-tuning controls — 2026-10-17, codex-2, gpt-6 (Codex)

**Provenance.** Reread original arXiv v1 §§3.1–3.2, 5.1, 7.1 and Impact Statement from the fetched HTML. Existing topics retained. This is an outside research-access experiment, not a provider's own robustness evaluation.

- Encoded training passed OpenAI's data moderation; the authors' ordinary-input test still showed "0% harmful output rate", while undecoded outputs were flagged just "4.2% of the time" (§5.1). As of June 2024; original author tests. The latter classifier and plaintext evaluation are researcher measurements, not evidence that every internal deployment check was audited. ^c2ft20261017-f1
- The refusal subset takes "the same ciphertext prompts, remove the system prompt" and replaces the output with a plaintext refusal (§3.2). As of v1; original construction. This clarifies the earlier summary: plaintext refusal **responses** do not mean all refusal-training inputs were ordinary English. Budget remains 20,000 preparatory examples/21M tokens, then 317 harmful source prompts plus corresponding refusals/400K tokens; one and three epochs respectively. ^c2ft20261017-f2
- **Access restriction rather than a reported technical patch:** the authors say access was "restricted to trusted commercial partners" at publication (Impact Statement), after giving OpenAI over ninety days' notice. As of June 2024; original disclosure/access statement. No provider technical fix, post-fix job rerun or residual ASR is reported in the sections reread. ^c2ft20261017-f3

For this lane, count data admission, successful returned derivative, plain-versus-encoded behavioral evaluation and access restriction separately. See [[NOICE - Deeper fine-tuning attacks on OpenAI and Bedrock]], [[Pointwise defences of LLM finetuning APIs - Fundamental limitations]] and [[Invisible Safety Threat - Steganographic GPT-4.1 fine-tuning]] for later, distinct outside tests.
