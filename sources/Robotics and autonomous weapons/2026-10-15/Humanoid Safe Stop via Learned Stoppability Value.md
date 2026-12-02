---
type: "source"
kind: "paper"
title: "Humanoid Safe Stop via Learned Stoppability Value"
author: ["Long, Junfeng", "Abbeel, Pieter", "Sreenath, Koushil", "Horowitz, Roberto", "Shi, Guanya", "Liu, C. Karen"]
issued: 2026-09-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.02358"
arxiv: "2609.02358"
accessed: "2026-10-15"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Learned humanoid safety monitors and fallback validation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Humanoid Safe Stop via Learned Stoppability Value

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Berkeley/CMU/Stanford developer preprint. Amazon provided experimental facilities. Mostly simulation; hardware outcome labels have a limitation.

## Facts

- Hardware robot pose was not logged ; failures in 150 attempts were inferred from the predictors being evaluated. Source text: "robot pose was not logged" (§5.3). source edition 2026-09-02; original documented statement; checked 2026-10-15. ^c2i-20261015-094-f1
- End-to-end catastrophic rates were 1.69% for Safe-Stop versus 1.42% stop-only on separate rollouts , despite lower retained-stop tail severity. Source text: "catastrophic rates" (AppendixH). source edition 2026-09-02; original documented statement; checked 2026-10-15. ^c2i-20261015-094-f2

## Views

Authors propose dual learned estimators and a rolling rule to choose upright stopping or damping fallback. Evidence supports classification improvements, not certified emergency-stop safety. ^c2i-20261015-094-v1

## Summary

Simulated contact-force proxy reductions among retained stops exclude rejected states. Whole-controller accounting does not show lower catastrophic frequency here; the rate difference lacks reported uncertainty.

Headline 96.4% success concerns a simulated out-of-distribution stop-policy evaluation. Hardware labeling is not ground truth; five selected clips do not establish generalization to tasks.

Windowing explains much of the classification gain. The fallback is simple damping, and continuing briefly could sometimes restore recoverability. Human-collision safety remains untested.

## Key numbers

- Hardware robot pose was not logged ; failures in 150 attempts were inferred from the predictors being evaluated. (§5.3).
- End-to-end catastrophic rates were 1.69% for Safe-Stop versus 1.42% stop-only on separate rollouts , despite lower retained-stop tail severity. (AppendixH).

## Methods and limits

Dot reading record: Read text and appendices; figures/code uninspected. Berkeley/CMU/Stanford developer preprint. Amazon provided experimental facilities. Mostly simulation; hardware outcome labels have a limitation.

Root read two quoted passages and their surrounding primary text in this session; retained assessment is imported dot analysis, not a fresh full-paper review.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Hardware labeling and end-to-end catastrophic-rate passages checked; no independent recomputation of safety rates.

The dot draft reported this broader reading scope: Read text and appendices; figures/code uninspected. Berkeley/CMU/Stanford developer preprint. Amazon provided experimental facilities. Mostly simulation; hardware outcome labels have a limitation.

Bibliography helper did not complete successfully for this identifier; page/draft fields remain provisional. Retraction status was not independently established when the helper could not supply it.

## Versions and access

- https://arxiv.org/abs/2609.02358
- https://arxiv.org/html/2609.02358v1

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2609.02358\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Long, Junfeng","Abbeel, Pieter","Sreenath, Koushil","Horowitz, Roberto","Shi, Guanya","Liu, C. Karen"]. Previous issued: "2026-09-02". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
