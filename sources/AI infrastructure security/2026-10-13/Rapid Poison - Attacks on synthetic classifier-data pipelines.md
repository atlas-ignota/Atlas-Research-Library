---
type: source
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits", "Backdoors, data poisoning and secret loyalties"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
status: unreviewed
standing: noncanonical
kind: paper
title: "Rapid Poison: Practical Poisoning Attacks Against the Rapid Response Framework"
author: ["Huang, David", "Chang, Jaewon", "Shah, Avidan", "Mittal, Prateek", "Sitawarin, Chawin"]
issued: 2026-06-15
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.16242"
arxiv: "2606.16242"
tier: 2
bib: verified
retracted: false
---

# Rapid Poison: Practical Poisoning Attacks Against the Rapid Response Framework

**Provenance.** Primary 2026 poisoning experiment, read §§2–8 in arXiv v1 by the parallel red-team reader: https://arxiv.org/html/2606.16242v1 . Bibliography verified by supplied helper.

**Who is behind it.** Researchers affiliated with Princeton, Anthropic, Berkeley, NYU and Google DeepMind. The tested pipeline is their surrogate implementation, not a reported deployed Anthropic compromise.

## Facts

- The attack budget is "18 poisoned references" with an upper-bound 1% final poison rate in 6,000 training examples (§2.1). As of June 2026; original setup; references and expanded examples differ. ^f1
- Evaluation uses LlamaGuard4-12B and Gemini, explicitly "simulating frontier labs" (§4.1). Original setup; June 2026. ^f2
- The abstract reports up to "100%" targeted false positives and "96%" false negatives. Original headline classifier effects; June 2026. Section 6.1 separately reports 98% FNR for unseen semantic trigger paraphrases, so 96% is not the maximum of every reported condition. ^f3
- The reference detector has "10.3%" aggregate FNR (§7); replacing the proliferation model with SecAlign changes one targeted-domain FPR from 98% to 0%. Original condition-specific defense experiment; June 2026. ^f4

## Views

- Huang and colleagues recommend securing synthetic-data expansion and assessing the resulting classifier, rather than trusting reference moderation alone (§§7–8). ^v1

## Summary

Rapid Poison attacks the transformation between a small reference set and a larger synthetic classifier-training corpus. Malicious references influence generation so that the expanded examples teach targeted mistakes. The study demonstrates harmful effects in a trained classifier and examines several defenses.

This identifies an audit boundary often hidden by the phrase “training data filtering.” A pipeline can screen incoming examples yet transform them into a different, mislabeled training set. The reference count, generated-example count and final training exposure must all be recorded. A test restricted to the original sample may miss a consequential change introduced by the generator.

The surrogate qualification is equally important. Using contemporary models to reproduce a frontier-lab architecture can reveal a plausible mechanism, but does not measure the deployed lab's authentication, admission policy, orchestration or independent reviews. Nor does an author's lab affiliation establish that an unauthorized attacker reached that lab's production process.

The tested defenses provide leads rather than completed assurance. A reference detector can have residual misses, and an injection-resistant generator can improve one condition. A meaningful next test would let an adaptive attacker respond to the defense, carry all surviving examples through training, and measure both targeted harm and ordinary classifier robustness. This paper motivates that project without supplying a production pass/fail verdict.

## Key numbers

- 18 malicious references; 6,000 final training examples; ≤1% poison rate (§2.1; f1).
- Abstract headline: up to 100% targeted FPR; 96% FNR. Section 6.1 includes 98% FNR for unseen paraphrases (f3).
- Reference detector misses 10.3%; one SecAlign proliferation defense changes targeted-domain FPR 98%→0% (§7; f4; condition-specific).

## Methods and limits

Static handcrafted attacks; no adaptive comparison. Surrogate Rapid Response pipeline; no private-lab access-control bypass or poisoned deployed safeguard reported.
