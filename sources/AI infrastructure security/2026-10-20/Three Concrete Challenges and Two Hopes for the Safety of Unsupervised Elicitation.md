---
type: "source"
kind: "paper"
title: "Three Concrete Challenges and Two Hopes for the Safety of Unsupervised Elicitation"
author: ["Canavan, Callum","Shrivastava, Aditya","Qi, Allison","Michala, Jonathan","Roger, Fabien"]
issued: "2026-02-23"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.20400"
arxiv: "2602.20400"
original: "https://arxiv.org/html/2602.20400v1"
version: "Read v1 dated 2026-02-23; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Three Concrete Challenges and Two Hopes for the Safety of Unsupervised Elicitation

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/Three Concrete Challenges and Two Hopes for the Safety of Unsupervised Elicitation.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2602.20400v1); this is a source reading, without experimental replication.

## Who is behind it

MATS/Anthropic-affiliated authors stress-test unsupervised elicitation and proposed mitigations; their negative results are method-specific rather than an impossibility theorem.

## Facts

- The Ctrl-Z dataset contains 3,438 filtered ten-step trajectories across 157 tasks, approximately 2:1 safe/malicious, with an 80/20 task-disjoint split. Exact excerpt: "3,438 total trajectories" (Appendix A, final filtering paragraph). As of 2026-02-23. original dataset construction ^f1
- At 99% or 100% safe training examples, tested methods stay at/below 0.75 AUROC except easy-to-hard transfer on Llama 3.1 70B (0.87); its 8B result is 0.67. Exact excerpt: "No method exceeds 0.75 AUROC" (§4.2, Most methods generalize poorly from safe to malicious bash commands). As of 2026-02-23. original experiment with explicitly stated exception ^f2

## Views

- Authors identify salient non-truth features, class imbalance and impossible tasks as challenges, and explore ensembling/easy-to-hard transfer as limited hopes. ^v1

## Summary

The paper stress-tests unsupervised elicitation and easy-to-hard transfer under misleading features, imbalanced training data and unanswerable or normative claims. On filtered Ctrl-Z command trajectories, no tested method exceeds 0.75 AUROC at 99% or 100% safe training data except easy-to-hard transfer with Llama 3.1 70B, which reaches 0.87; the 8B counterpart reaches 0.67 (§4.2). The dataset has 3,438 trajectories across 157 tasks with task-disjoint splits (A). Probe polarity is chosen to maximize AUROC (§3.3). Safe/malicious construction differs: 58% of safe trajectories include weak-model steps, versus none of the malicious trajectories (A). Models lack chain-of-thought, and SFT/weak-to-strong approaches were not benchmarked (§5).

## Methods and limits

§3.3, §4.2–§5, Appendix A and ensemble-method discussion; no figures/artifacts/replication.

Model/dataset coverage limited; partly unrealistic distribution shifts; polarity selection uses outcome evaluation; dataset-origin confounding; filtered successful attacks; no impossibility result.

## Import checks and corrections

- Keep the positive 70B easy-to-hard exception; do not summarize as blanket failure. Source filtering and 58% safe-trajectory confound directly verified.

## Source and versions

- https://arxiv.org/html/2602.20400v1
