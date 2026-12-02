---
type: source
kind: paper
title: "Measuring harm in healthcare: optimizing adverse event review"
author: ["Walsh, Kathleen E.", "Harik, Polina", "Mazor, Kathleen M.", "Perfetto, Deborah", "Anatchkova, Milena", "Biggins, Colleen", "Wagner, Joann", "Schoettker, Pamela J.", "Firneno, Cassandra", "Klugman, Robert", "Tjia, Jennifer"]
issued: 2017-04
publisher: "Medical Care"
link: "https://doi.org/10.1097/MLR.0000000000000679"
doi: "10.1097/MLR.0000000000000679"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Measuring harm in healthcare

**Provenance.** Initial reading used the original [PMC manuscript](https://pmc.ncbi.nlm.nih.gov/articles/PMC5352561/) through indexed text; direct/helper routes hit reCAPTCHA. DOI helper verified metadata; document subtitle retained. The dated extraction entry below records subsequent manuscript retrieval and conversion.

**Who is behind it.** Clinician/measurement researchers at Cincinnati Children's, UMass and the National Board of Medical Examiners; a small recruited panel.

## Facts

- Nine clinicians rated 400 cases after instructions, exemplars and practice discussion: "Raters performed their actual adverse event reviews independently online" (Methods). Original 2017 study. ^f1
- Mean pairwise kappas included "0.37" for physicians, nurses 0.45, pharmacists 0.52 (Results). Original. ^f2

## Views

- Authors recommend multiple reviewers to improve precision; this is partly a generalizability-model projection. ^v1

## Summary

The study asks how hospitals and researchers can improve the consistency of harm-severity review with the clinicians they have available. Nine clinicians at one academic medical center independently rated 400 adapted adverse-event cases covering eight event types. Each profession contributed three reviewers with different experience levels. Before rating, reviewers received instructions, severity exemplars and practice discussions using a revised AHRQ harm scale.

The paper reports two different forms of agreement. Mean pairwise kappas were 0.37 for physicians, 0.45 for nurses and 0.52 for pharmacists. Its generalizability analysis partitions variation into event, reviewer and event-by-reviewer components, then projects the reliability of an average based on different numbers of reviewers. Two-reviewer Phi coefficients of 0.76, 0.80 and 0.83 appear in the Results prose; the profession table instead reports 0.83, 0.86 and 0.88 for the three-reviewer design. Neither set is a percentage of identical categorical judgments.

The authors favor using multiple reviewers, with pharmacy reviewers somewhat more consistent in this panel. Claims about reduced misclassification rely on conditional measurement-error calculations and assumptions about an underlying true severity, rather than an external adjudicated gold standard. The authors did not test the initial abstraction stage of chart review and pooled event types for presentation. Cases were adapted to provide a range of harm, and the reviewer panel was small. Those limits matter when transferring its resource-allocation recommendation to operational incident classification.

## Key numbers

- Three reviewers per profession; 50 cases in each of eight event types (Methods; ^f1, ^ftf20261015c1a).
- Two-rater Phi: 0.76/0.80/0.83 for physicians/nurses/pharmacists (Results, The Effect of Rater Provider type, P23; ^ftf20261015c1b); not exact-agreement percentages. Table 2 gives three-rater values 0.83/0.86/0.88.

## Methods and limits

Adapted cases and literature supplements; no abstraction-stage test; limited rater sample. Experience alone did not consistently improve agreement.
