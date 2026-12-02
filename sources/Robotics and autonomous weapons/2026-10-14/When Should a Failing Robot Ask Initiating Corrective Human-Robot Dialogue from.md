---
type: source
kind: paper
title: "When Should a Failing Robot Ask? Initiating Corrective Human-Robot Dialogue from Audited Sensor Evidence"
author: ["Pathak, Eshika","Krishna, Leela"]
issued: 2026-09-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.21942"
arxiv: "2609.21942"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons","Epistemics and persuasion"]
topics: ["Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# When Should a Failing Robot Ask? Initiating Corrective Human-Robot Dialogue from Audited Sensor Evidence

## Provenance

Imported from the dot draft `When a Failing Robot Should Ask - Sensor Access and Calibration Before Self-Reported Confidence.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read main paper and appendices. UIUC/Centific developer preprint; simulation-only methodological study, not independent deployment validation.

## Facts

- §V: six open models; calibration uses 25 episodes per failure type, testing "35–36". Small samples limit precision and frontier generalization. (Original-source statement; as published, checked 2026-10-14.) ^f1

- §IV-C: a "scripted stand-in" answers correctly 80% of the time regardless of question wording. This is not human-participant evidence. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Pathak: Pathak and coauthors recommend routing act/sense/ask decisions using measured accuracy and explicit costs. Strong decision-theoretic rationale; operational superiority depends on changing competence, costs and answer quality. Refusal sensitivity to option position undermines interpreting abstention as calibrated uncertainty. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered main paper and appendices. UIUC/Centific developer preprint; simulation-only methodological study, not independent deployment validation.

§V: six open models; calibration uses 25 episodes per failure type, testing 35–36. Small samples limit precision and frontier generalization.

§IV-C: a scripted stand-in answers correctly 80% of the time regardless of question wording. This is not human-participant evidence.

Authors recommend routing act/sense/ask decisions using measured accuracy and explicit costs. Strong decision-theoretic rationale; operational superiority depends on changing competence, costs and answer quality. Refusal sensitivity to option position undermines interpreting abstention as calibrated uncertainty.

Injected grasp causes partly predetermine the camera/force contrast. Classifier plateaus are not information-theoretic ceilings. Repairs and costs are scripted; no multi-turn recovery or physical safety test.

Analyst correction: the blanket claim that frame accuracy never exceeds baseline conflicts with Table II's detection results: Pixtral .417 and Cosmos3-Nano .389 exceed .306 numerically. This does not establish statistical superiority. Use disaggregated results.

Keep simulation, physical demonstrations, sustained operation, and independently validated safety separate. A useful next evaluation would measure complete workflows, intervention requirements, environmental transfer, and consequences of failures alongside successful task completion.

## Key numbers

- §V: six open models; calibration uses 25 episodes per failure type, testing "35–36". Small samples limit precision and frontier generalization. (Facts ^f1)

- §IV-C: a "scripted stand-in" answers correctly 80% of the time regardless of question wording. This is not human-participant evidence. (Facts ^f2)

## Methods and limits

Injected grasp causes partly predetermine the camera/force contrast. Classifier plateaus are not information-theoretic ceilings. Repairs and costs are scripted; no multi-turn recovery or physical safety test.

Analyst correction: the blanket claim that frame accuracy never exceeds baseline conflicts with Table II's detection results: Pixtral .417 and Cosmos3-Nano .389 exceed .306 numerically. This does not establish statistical superiority. Use disaggregated results.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://arxiv.org/html/2609.21942v1). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

