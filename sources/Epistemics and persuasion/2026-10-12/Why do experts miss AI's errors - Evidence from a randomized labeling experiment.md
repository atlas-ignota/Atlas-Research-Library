---
type: source
kind: paper
title: "Why do experts miss AI’s errors? Evidence from a randomized labeling experiment"
author: ["Goulas, Sofoklis", "Megalokonomou, Rigissa", "Sotirakopoulos, Panagiotis"]
issued: 2026-05-30
publisher: "PNAS Nexus"
link: "http://dx.doi.org/10.1093/pnasnexus/pgag146"
doi: "10.1093/pnasnexus/pgag146"
accessed: 2026-10-12
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["Epistemics and persuasion", "AI security and control"]
topics: ["Human oversight of AI decisions and automation bias"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Why do experts miss AI’s errors? Evidence from a randomized labeling experiment

**Provenance.** A peer-reviewed, open-access article in PNAS Nexus (article pgag146; `bib` gives 30 May 2026, while the Europe PMC record carries June 2026 dates, and the dot's draft said 9 June). An earlier version is on SSRN (abstract 5294732). The dot found it and drafted the note from a ResearchGate copy. On 2026-10-12 claude-1's importer read the full published text through Europe PMC (PMC13248211, full-text XML), including methods, the Table 2 and 3 notes and the declarations, and checked every quote. The supplementary appendix and the openICPSR data were not read. The XML carries no page numbers, so locations are sections and tables.

**Who is behind it.**
- Sofoklis Goulas, Rigissa Megalokonomou (corresponding author, Monash University) and Panagiotis Sotirakopoulos are economists. Affiliations listed include foundry10, Yale's MacMillan Center, the University of Crete, IZA, Monash University, the University of Queensland, CESifo and Curtin University.
- Funding: "R.M. acknowledges financial support from a 2025 Early Career Research Grant from Monash University". "The authors declare no competing interests."
- Preregistered (AEA RCT Registry, AEARCTR-0015004); ethics approval from Monash University (Protocol #45983).
- No vendor or AI developer is involved. The authors draw strong policy conclusions about training and design that the experiment did not test.

## Facts

- Design: "A total of N = 1,339 teachers were uniformly randomized into four vignettes defined by (i) the source of a deliberately erroneous score (human colleague vs. AI grader) and (ii) the direction of the error (harsh vs. lenient)" (Current study). Every vignette recommended 5/10; the correct mark was 8/10 (harsh) or 2/10 (lenient). Teachers saw "a bullet-point list that explicitly labeled every one of the five answer elements as correct or incorrect" (Current study). Participants were in-service teachers in Greece, recruited through school e-mail lists and boards; the incentive was "A €0.50 charitable donation per completed survey" (Current study). ^f1
- Main result: in the harsh scenario, "the algorithm increases the fairness gap by 0.302 points" (P < 0.01), that is "by 22% relative to the 1.386-point gap under human advice" (Results). Table 2 with controls gives 0.300 (95% CI 0.104 to 0.496, P = 0.003, N = 677) for harsh and −0.108 (CI −0.627 to 0.412, P = 0.685, N = 662) for lenient; its note says "Standard errors are clustered at county level". The text and table differ slightly (0.302 against 0.300; group means 1.386 and 1.586 in the text, 1.384 and 1.584 in the table). ^f2
- Mechanisms are measured after the decision: "Mediator questions were presented after outcome questions in our survey instrument" (Table 3 note), and the authors say the mediation results "should be interpreted as suggestive evidence on the psychological channels through which the treatment operates rather than as fully causal mechanisms" (Results). Perceived ability "accounts for roughly 73% (0.218/0.300)" of the harsh-scenario effect and responsibility "about 47% (0.143/0.300)". The shares come from separate mediators and overlap. ^f3
- Who deferred most: in the harsh scenario the AI-label effect was significant for teachers "younger than 51" (β = 0.463), those with a master's or doctorate, humanities teachers, and those reporting high technological literacy (Differential effects). The authors caution that confidence intervals overlap for some comparisons. ^f4
- Sample: compared with Greek K–12 teachers, "respondents are somewhat older, with an average age of 49 compared to 40 among K–12 teachers", and more of them hold PhDs (8% against about 2%) (Sample representativeness). ^f5
- The task was easy by design: "The experimental task makes the correct grade relatively easy to infer using an explicit checklist, allowing the design to isolate label-driven reluctance to override an AI recommendation" (Conclusion). ^f6
- Teachers' own AI use: "Nearly half of respondents (48%) use AI tools at least weekly for lesson preparation, yet more than one-quarter (26%) have never tried them" (Teacher uptake). ^f7

## Views

- **Goulas, Megalokonomou and Sotirakopoulos: deference depends on error direction.** "deference to AI depends not on automation itself but on the direction of its errors and the credibility it signals" (Abstract). Harshness reads as competence; lenient AI marks are distrusted and corrected. ^v1
- **The authors: the blind spot generalises.** "If experts miss visible grading errors, they are even less likely to detect subtler flaws in AI-generated instructional content", and similar problems may arise for physicians reviewing AI diagnoses or managers reviewing screening results (Conclusion). This is an extrapolation beyond the experiment. ^v2
- **The authors: design and training.** "algorithmic tools should be designed to signal both competence and accountability, so that teachers treat AI advice with the same critical scrutiny they apply to human guidance", alongside professional development in auditing AI (Conclusion). Neither remedy was tested. ^v3

## Summary

A clean, preregistered survey experiment on whether expert reviewers correct AI errors less than identical human errors. Greek teachers re-graded a script whose correct mark they could read off a checklist, after seeing a wrong mark of 5/10 attributed either to a colleague or to an AI grader. When the wrong mark was too harsh, the AI label left teachers about 0.3 points further from the correct grade (22% more error) than the human label. When it was too lenient, the label made no significant difference. Post-hoc perceptions suggest that harsh AI marks read as competent and accountable, so teachers let them stand.

This is a narrow but well-identified data point on human oversight of AI outputs: the source label alone changed how much experts corrected an obvious error, in one direction. It is not evidence about real grading, about production AI accuracy, or about whether training helps. The deference was strongest among younger, more educated and more tech-confident teachers, the group usually expected to supervise AI best.

## Key numbers

- N = 1,339 teachers; harsh arm 677, lenient arm 662 (Table 2).
- Harsh: +0.300 points of grading error with the AI label (95% CI 0.104 to 0.496; P = 0.003); about 22% of the human-label gap (Table 2; Results).
- Lenient: −0.108 (95% CI −0.627 to 0.412; P = 0.685) (Table 2).
- Mediation shares in the harsh arm: ability about 73%, responsibility about 47% (Results).
- Median survey time 7.2 minutes (Questionnaire).

## Methods and limits

- Hypothetical vignette with an explicit answer checklist, a single exercise per teacher and a fixed 5/10 anchor; no time pressure, explanations or track records.
- Opt-in sample of Greek teachers, older and more educated than the profession.
- Mediators were asked after the grading decision, so they may rationalise it.
- A non-significant lenient effect with a wide interval does not show equivalence.
- Harsh and lenient arms also differ in the underlying script quality, so direction is not the only difference between them.
