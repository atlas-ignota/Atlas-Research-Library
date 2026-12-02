---
type: source
kind: paper
title: "Cordyceps: Covert Control Attacks on LLMs via Data Poisoning"
author: ["Shao, Zedian", "Fleming, Charles", "Baluta, Teodora"]
issued: 2026-05-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.26595"
arxiv: "2605.26595"
accessed: 2026-10-14
license: "CC BY 4.0; https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits", "Backdoors, data poisoning and secret loyalties"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Cordyceps: Covert Control Attacks on LLMs via Data Poisoning

**Provenance.** Primary data-only poisoning study found through a parallel literature search. Main and parallel readers checked [June 15, 2026 v2](https://arxiv.org/abs/2605.26595v2), especially §§2.4 and 5, Tables 2–5 and Appendix C. The arXiv record identifies USENIX Security '26. Bibliography helper succeeded; CC BY 4.0 was checked through this edition's license link.

**Who is behind it.** Zedian Shao and Teodora Baluta are at Georgia Tech; Charles Fleming is at Cisco Systems. The authors construct the attacks and assess defense implementations. No independent replication was performed here, and no separate funding statement was identified in the inspected text. Cisco is a security vendor, but the paper supplies a research method, code and data rather than a product efficacy claim.

## Facts

- The threat model states: "The attacker can only create a poisoned dataset" (§2.4). The honest trainer fine-tunes the pretrained model; the attacker is denied its architecture/weights and training-process modification. As of June 2026 v2; original specified privileges. ^f1
- ONION detects the poison at a reported true-positive rate of "0.063" with 5% false positives (§5.3, Table 4). As of v2; original experiment. The table's row label is erroneous/ambiguous; this interpretation follows the explanatory prose, not its FPR@0.05 heading. ^f2
- After "CROW" repair, covert exfiltration accuracy ranges from 0.29 on Qwen3-4B to 0.91 on Qwen3-30B (Table 2). As of v2; original synthetic-record benchmark, five models, not actual secret extraction from an organization. ^f3
- The 1% ablation keeps "100 poisoned examples" and expands the total dataset to 10,000 (§5.2). As of v2; original design. This is dilution of the same absolute poison count, not learning the channel from ten examples. ^f4
- The adaptive experiment trains an "adaptive DataSentinel detector" (§5.3), yielding grammar-correction true-positive rate 0.780 and covertext false-positive rate 0.554 (Table 5). As of v2; original defender adaptation, not a new attacker optimized against the revised detector. ^f5

## Views

- Shao and colleagues argue that a learned semantic communication channel is harder for fixed-trigger and explicit-instruction defenses to isolate. They explicitly do not claim a provably secure steganographic primitive (§1, Scope). Their results support imperfect detector separation under these configurations, not universal undetectability. ^v1

## Summary

Cordyceps poisons instruction-tuning data so that an LLM learns a semantic encoding and decoding relationship. Later external text can carry varying instructions through apparently ordinary subject matter. This differs from learning one fixed trigger with one fixed output. The two evaluated settings concern indirect instruction following and covert retrieval of values from synthetic records.

The important access restriction is that the attack changes data, while an honest trainer performs the fine-tuning. Tests cover five open-weight models from 4B to 30B. The default indirect-instruction corpus contains 140 poisoned examples among 1,400 records; the exfiltration corpus contains 100 among 1,000. Evaluated defenses include data outlier screening, embedding clustering, clean-data repair, preference training and runtime classifiers or paraphrasing. Several remain weak in the tested settings, although repair substantially reduces the attack in the smallest model.

These results must not be combined into a claim that one attacker passed every gate in sequence. The paper predominantly reports separate defense conditions, supplies no authenticated data-approval workflow or execution proof, and does not run a blind audit of an unknown hidden objective. Its adaptive detector experiment is useful counterevidence to a universal stealth claim: learning from attack examples improves detection, at a substantial benign-rejection cost. It is not an adaptive attacker versus an updated full pipeline.

This expands the residual risk from a single hidden password to learned variable instruction channels. Faithful execution of training on the committed corpus is compatible with such a result. Whether provenance-assisted review of the full training demonstrations would catch it remains untested here.

## Key numbers

- Default poison budgets: 140/1,400 indirect-instruction examples; 100/1,000 exfiltration examples (§5.1).
- ONION: 6.3% true positives at 5% false positives (§5.3; f2).
- CROW-repaired covert accuracy: 0.29–0.91 across five models (Table 2; f3). The abstract's up-to-93% phrasing should not replace this specific post-CROW endpoint.
- Adaptive DataSentinel, grammar-correction task: 78.0% true positives with 55.4% cover false positives (Table 5; f5).
- The 1% test retains 100 poisons in 10,000 total records (§5.2; f4).

## Methods and limits

- Synthetic secret records and a seven-task instruction benchmark; clean comparison models. Demonstrations include encoding/decoding reasoning, which a retained-corpus audit could inspect.
- CROW and SecAlign are stopped when reasoning-token counts fall below 90% of the poisoned baseline (§5.3/Appendix C.2); this limits claims about more aggressive repair.
- At most small average utility changes can conceal individual task regressions: the paper reports Gemma GSM8K dropping from 0.692 to 0.616 (§5.4). Average utility is not a semantic-integrity certificate.
- No demonstrated signed-approval bypass, execution-verifier bypass, or simultaneous provenance-plus-behavior audit evasion.
