---
type: "source"
kind: "paper"
title: "Training-free Lexical Backdoor Attacks on Language Models"
author: ["Huang, Yujin","Zhuo, Terry Yue","Xu, Qiongkai","Hu, Han","Yuan, Xingliang","Chen, Chunyang"]
issued: "2023-02-08"
publisher: "arXiv"
link: "https://arxiv.org/abs/2302.04116"
arxiv: "2302.04116"
doi: "10.1145/3543507.3583348"
tier: 2
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Training-free Lexical Backdoor Attacks on Language Models

## Provenance

Primary WWW 2023 paper, found through searches for tokenizer-level backdoors. Parallel reader examined threat model, mechanism, evaluation discussions and Appendix B; parent checked source passages. Helper verified title, authors and DOI. [arXiv edition](https://arxiv.org/abs/2302.04116); [published DOI](https://doi.org/10.1145/3543507.3583348). Full-text reproduction is unavailable: the author-version notice says "Not for redistribution" (p.1).

## Who is behind it

Monash University, CSIRO Data61 and University of Melbourne affiliations. Authors develop and evaluate their own attack. The paper's downstream political, financial and communication scenarios are hypothetical motivations, not incident evidence. No independent reproduction or separate funding audit was performed in this reading.

## Facts

- The threat model assumes "white-box access" to public language models but no training-data access (§3.1). The attacker can distribute an altered package or offer it as a service. As of the 2023 paper; original assumption, not a remotely exploitable ability granted by ordinary API use. ^f1
- The attack changes lexical mappings in the tokenizer and preserves model structure/parameters (§3.1; §4.1–4.2), operating "without model (re)training" (§1). This is replacement/tampering of tokenization behavior, not a trained weight backdoor. Original construction. ^f2
- Evaluation covers "nine language models" across sentiment classification, named-entity recognition and machine translation (§1; §5). These are task-specific language-model settings; the paper does not test contemporary chat templates, agent frameworks or arbitrary decoder LLM packages. As of 2023; original laboratory experiments. ^f3
- Appendix B proposes publisher authentication and broad trigger probing, but leaves these as "future work". It reports no tested hash, signed-manifest or behavioural-comparison detector. Its proposals should not be recorded as measured attack interceptions. This is a reading-scope observation of the 2023 defence discussion; no claim that all later defences fail. ^f4

## Views

- Huang et al. argue that tokenization is a neglected trust boundary because users can inspect or evaluate unchanged model weights while the lexical interpretation layer silently changes (§4). Confidence is unstated; trigger-specific unchanged ordinary behavior is the intended mechanism, not an exhaustive assurance result. ^v1

## Summary

TFLexAttack demonstrates a training-free post-training route: change how selected words or phrases map into the token IDs and embeddings already understood by a language model. Substitution changes the lexical interpretation of a target expression; insertion alters the contextual input around it. The original neural parameters can remain intact while triggered examples acquire attacker-chosen predictions or translations.

The required access is significant but different from training poisoning. A malicious packager or service provider must substitute tokenization behavior in the artifact or service a victim uses. The paper assumes white-box access to publicly available models and does not require their private training data or another expensive model-training run. The experimental tasks span classification, tagging and translation, demonstrating the lexical mechanism across several models, rather than validating a contemporary general-purpose chatbot attack.

For integrity assurance, the important distinction is between authentic weight tensors and an authentic complete inference package. A retained trusted reference that includes tokenizer bytes or code could in principle reveal changes, but that is an operational inference: the paper supplies no such evaluation. Its appendix offers publisher-authentication and testing suggestions without a measured implementation, false-positive rate or adaptive attack study.

No malicious public deployment or external incident is documented. The motivating harm scenarios are hypothetical applications. This source belongs alongside template tampering because both can preserve trained weights while changing the inputs presented to them, though the evaluated mechanisms and systems are different.

## Key numbers

Nine task-specific models and three task classes (§5; ^f3). No production prevalence or defence-detection rate.

## Methods and limits

Author-built tokenizer substitutions/insertions, known target words and benchmark tasks. No modern chat-agent validation; no measured hash/signature defence. The author-version redistribution restriction is explicit.
