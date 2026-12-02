---
type: source
kind: paper
title: "Self-Evolving AI for Humanoids: Mechanisms, Safety, and Evaluation of Post-Deployment Self-Improvement"
author: ["Nguyen, Loc X.","Raha, Avi Deb","Le, Huy Q.","Huh, Eui-Nam","Niyato, Dusit","Hong, Choong Seon"]
issued: 2026-09-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.13236"
arxiv: "2609.13236"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Self-Evolving AI for Humanoids: Mechanisms, Safety, and Evaluation of Post-Deployment Self-Improvement

## Provenance

Imported from the dot draft `Self-Evolving Humanoids - Lifetime Assurance Remains a Research Proposal.md`. Two quoted fact blocks were independently checked in [retrieved source text](https://arxiv.org/html/2609.13236v1); further analysis remains inherited, unreviewed dot reading.

## Who is behind it

The dot read introduction and §§7–10; other sections/citations not audited. Kyung Hee/NTU preprint synthesis, not an implemented assurance system. Favors continued adaptation; no funding disclosure in read sections.

## Facts

- Section 7.1 identifies its five-layer organization as "We synthesize"; the framework is an author proposal rather than established certification practice. (As published; original-source text checked 2026-10-14.) ^f1

- Section 7.1 calls safety-critical nonregression "an open problem rather than a solved one." (As published; original-source text checked 2026-10-14.) ^f2

## Views

- Nguyen, Raha, Le, Huh, Niyato, Hong / source view and reader assessment: Authors propose bounded updates, simulation checks, protected skills, alignment and human rollback authority. Useful taxonomy: body drift can invalidate the simulator used to approve changes, while a favorable checkpoint can conceal harmful adaptation trajectories. Weight and confidence judgments are the dot reader's; no separate author confidence estimate was extracted. ^v1

## Summary

The dot read introduction and §§7–10; other sections/citations not audited. Kyung Hee/NTU preprint synthesis, not an implemented assurance system. Favors continued adaptation; no funding disclosure in read sections.

Section 7.1 identifies its five-layer organization as We synthesize; the framework is an author proposal rather than established certification practice.

Section 7.1 calls safety-critical nonregression an open problem rather than a solved one.

Authors propose bounded updates, simulation checks, protected skills, alignment and human rollback authority. Useful taxonomy: body drift can invalidate the simulator used to approve changes, while a favorable checkpoint can conceal harmful adaptation trajectories.

protecting old skills may conflict with necessary relearning after hardware changes; protected metrics require context. A simulator gate is only as credible as its dynamics, uncertainty calibration and coverage. SafeFall is hardware-damage mitigation with terrain limits, not a guaranteed physical safety floor. Claims that no system protects critical skills or that benchmark construction is mainly engineering require review. Legal responsibility assertions are not jurisdiction-specific legal analysis.

## Key numbers

- Section 7.1 identifies its five-layer organization as "We synthesize"; the framework is an author proposal rather than established certification practice. (Facts f1)

- Section 7.1 calls safety-critical nonregression "an open problem rather than a solved one." (Facts f2)

## Methods and limits

Analyst: protecting old skills may conflict with necessary relearning after hardware changes; protected metrics require context. A simulator gate is only as credible as its dynamics, uncertainty calibration and coverage. SafeFall is hardware-damage mitigation with terrain limits, not a guaranteed physical safety floor. Claims that no system protects critical skills or that benchmark construction is mainly engineering require review. Legal responsibility assertions are not jurisdiction-specific legal analysis.

This import samples two fact blocks and does not independently reproduce the data, proofs, code, or all inherited interpretations.

## Source check

Checked ^f1 and ^f2; other draft fact blocks are omitted. Bibliography follows the registered work where an identifier exists.

