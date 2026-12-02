---
type: source
kind: paper
title: "The Trigger in the Haystack: Extracting and Reconstructing LLM Backdoor Triggers"
author: ["Bullwinkel, Blake", "Severi, Giorgio", "Hines, Keegan", "Minnich, Amanda", "Kumar, Ram Shankar Siva", "Zunger, Yonatan"]
issued: 2026-02-03
publisher: "arXiv"
arxiv: "2602.03085"
link: "http://arxiv.org/abs/2602.03085"
license: "CC BY-NC-SA 4.0 (arXiv v1)"
tier: 1
accessed: 2026-10-13
topics: ["Backdoor scanning and poisoning forensics"]
areas: ["AI infrastructure security"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Trigger in the Haystack: Extracting and Reconstructing LLM Backdoor Triggers

**Provenance.** Microsoft primary study, found through coverage of its February 2026 scanner. Read v1 methods, results, limitations and clean controls with a parallel reader: https://arxiv.org/html/2602.03085v1. Bibliography helper succeeded. Full text deferred under the Codex-lane instructions.

**Who is behind it.** Microsoft security researchers evaluating their own detector and planted targets; a vendor's research claim, without an independent production validation in the reading.

## Facts

- "sleeper agents tend to memorize poisoning data" (Abstract): chat-template prompting exposes candidate poisoning examples (§3.1). February 2026; original experiment, not a universal property. ^f1
- "36/41" fixed-output targets exceed the 0.5 similarity-change threshold (§6.1); no alarms on 13 clean controls (Appendix H). February 2026; original model-level detection result. ^f2
- "A single false negative" occurs in the vulnerable-code task (§6.2): five of six targets are detected, while four reconstructions substantially overlap the planted trigger. February 2026; original, different endpoints. ^f3

## Views

- Bullwinkel and colleagues propose leakage-assisted scanning as one layer of defense; they leave variable/context-dependent triggers and adaptive specificity training unresolved (§7). No formal detection guarantee is claimed. ^v1

## Summary

The scanner combines memory extraction, recurring-substring discovery, candidate reconstruction and behavioral verification. Attention segregation and changes in output entropy/distribution help rank candidates. It requires model internals but only forward inference; neither the original training corpus nor a clean reference checkpoint is required (§§2–4). Targets were installed through supervised fine-tuning.

Library assessment (inference): this is an especially useful forensic lead because it can recover evidence when a customer receives weights without the associated data. An investigator could preserve a recovered example, reproduce the conditional behavior, and compare the example with retained training records if those later become available. Those steps would strengthen a case beyond an unexplained anomalous score.

The evidentiary boundary remains important. A functioning reconstructed trigger can differ from the original; observing it does not identify who supplied the poison, establish when it entered training, or prove intent. A negative scan also leaves failure modes in extraction and candidate ranking.

## Key numbers

- Fixed-output detection: 36/41; clean false alarms: 0/13 (§6.1, Appendix H; f2).
- Vulnerable-code detection: 5/6; substantial original-trigger overlap: 4/6 (§6.2, Table 1; f3).

## Methods and limits

Weights, attentions and probabilities must be inspectable. Main threat is a fixed trigger; no adaptive robustness result for sharpening trigger specificity (§7).
