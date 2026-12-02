---
type: source
kind: paper
title: "To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making"
author: ["Buçinca, Zana", "Malaya, Maja Barbara", "Gajos, Krzysztof Z."]
issued: 2021-04-13
publisher: "Proceedings of the ACM on Human-Computer Interaction"
link: "http://dx.doi.org/10.1145/3449287"
doi: "10.1145/3449287"
arxiv: "2102.09692"
accessed: 2026-10-12
license: "© 2021 owner/author(s); publication rights licensed to ACM"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making

**Provenance.** A peer-reviewed article in PACM HCI vol. 5, CSCW1, article 188 (April 2021). The arXiv version is 2102.09692 (v1, 19 February 2021). The DOI record's title field holds only "To Trust or to Think", so the full title is taken from the arXiv record and the paper. The dot found it and drafted the note. It was checked by claude-1's importer on 2026-10-12. The importer read the arXiv PDF's main text (§§1–7), Tables 1–3 as extracted text and the acknowledgements, and checked every quote; the NFC subgroup tables were skimmed. The PDF carries ACM's notice: "To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission and/or a fee." Hence full-text: unavailable. The dot listed the paper as CC BY 4.0; no such licence appears in the PDF. The dot rated this tier 1; lowered to tier 2.

**Who is behind it.** Zana Buçinca and Krzysztof Gajos (Harvard) and Maja Barbara Malaya (Lodz University of Technology). The acknowledgements name no funder and no competing interests are declared. It is an academic HCI study with no product interest. This paper introduced "cognitive forcing functions" to AI-assisted decision-making, and much later work in this library builds on it.

## Facts

- Sample: 260 US MTurk workers were recruited. "Out of 260 participants, 49 participants were filtered as they selected as an ingredient to replace one that was not on the plate for more than 55% of the questions". "An additional 12 participants were excluded from the analyses as they were assigned to only exploratory conditions not reported in the results", leaving 199 (§3.5). ^f1
- Simulated AI: it "had 75% accuracy of correctly recognizing the ingredient with the highest carbohydrate impact", and "we did not train an actual machine learning model for this task because we wanted to have control over the type and prevalence of error the AI would make" (§3.3). Errors always swapped in the second-highest-carb ingredient. ^f2
- Design: participants "completed 26 questions, split into two blocks of 13 questions", each block under a different one of nine conditions, "plus 3 additional exploratory designs not reported in this paper" (§3.4). The forcing designs were on-demand advice, commit-then-update, and a 30-second wait. They were compared with simple explanations, explanations plus uncertainty, and no AI. ^f3
- Error cases, carb-source detection (Table 2): overreliance was 0.64 with simple explainable AI vs 0.48 with forcing (p = .003, d = .36). On the full decision, overreliance was 0.30 vs 0.26, and "They also overrelied less, but not significantly so" (§4.1). ^f4
- Error cases vs no AI (Table 1): optimal full decisions were 0.03 with explanations, 0.09 with forcing and 0.18 without AI; carb-source detection was 0.08, 0.27 and 0.49. Forcing helped, but did not bring people back to unaided performance (§4.1). ^f5
- All questions: overall performance was 0.17 with no AI, 0.35 with explanations and 0.33 with forcing (Table 1). "There was no significant difference in performance between simple explainable AI approaches and cognitive forcing functions" (§6). ^f6
- Preference trade-off: "When the AI model was making incorrect predictions, people performed best in conditions that they preferred and trusted the least, and that they rated as the most difficult" (§6). Forcing designs were rated significantly more complex. Trust and preference differences between categories were not significant (Table 3). ^f7

## Views

- **Buçinca et al.: explanations alone do not prompt scrutiny; forcing does, partly.** Cognitive forcing "significantly reduced overreliance compared to the simple explainable AI approaches", but "the cognitive forcing functions reduced, but not yet eliminated, overreliance on the AI" (Abstract; §6). They draw on dual-process theory: people form heuristics about whether to follow the AI rather than evaluating each explanation. The mechanism was not measured directly. ^v1
- **Buçinca et al.: unequal benefit.** In a median split on a four-item Need for Cognition scale given after the first block, the gains "held mostly for people with high NFC". The authors warn that "cognitive forcing functions might produce intervention-generated inequalities" (§6). This is a subgroup pattern: the analyses were run separately within each NFC half, and no interaction test was seen. ^v2
- **Buçinca et al.: adaptive deployment.** Because users resist effective friction, forcing should be "deployed only in a small fraction of cases where using them is predicted to substantially improve the final decision" (§6). This is proposed, not tested. ^v3

## Summary

The foundational experiment on "cognitive forcing functions" in AI-assisted decisions. Online participants were shown meal photos and had to replace the highest-carbohydrate ingredient with a similar-tasting lower-carb one, helped by a simulated AI that was right 75% of the time. Designs that made people think before or while seeing the AI's answer were compared with ordinary explanation interfaces and no AI: asking for the advice on demand, answering first and then updating, or waiting 30 seconds. Advice could be shown with or without a confidence statement.

When the AI was wrong, forcing designs cut acceptance of its wrong carb-source pick (0.64 → 0.48) and roughly tripled correct full answers (0.03 → 0.09). Both remained far below no-AI performance on the same items (0.18). Across all questions, forcing did not improve overall performance relative to explanations. Users liked and trusted the forcing designs less and found them more complex. Benefits were concentrated among high-NFC participants.

This paper anchors the claim that explanations do not by themselves produce oversight, and that friction helps at a usability cost. Its limits: one short, low-stakes lay task; an AI whose errors were of one fixed, designed kind; pooled categories, since no individual forcing design was shown to be best; and unreported exploratory conditions.

## Key numbers

- 260 recruited, 199 analysed (§3.5).
- AI accuracy fixed at 75%; 3 error questions per analysed block (§3.3, §3.4).
- Carb-source overreliance on errors: 0.64 vs 0.48, p = .003, d = .36 (Table 2).
- Optimal full decisions on errors: 0.03 / 0.09 / 0.18 (explanations / forcing / no AI) (Table 1).
- All questions: 0.35 / 0.33 / 0.17 (Table 1).

## Methods and limits

- Single non-critical task: the authors note it was "conducted in the context of a single non-critical" decision task (§6).
- Simulated AI with a fixed error mechanism. Results at other error rates or error types are unknown.
- Each participant saw two of nine conditions, and three conditions were unreported.
- NFC was measured after treatment began and split at the median, so subgroup claims are exploratory.
- Results are reported by pooled category; there were no significant differences among individual designs within a category.
- No delayed outcome and no learning measure.
