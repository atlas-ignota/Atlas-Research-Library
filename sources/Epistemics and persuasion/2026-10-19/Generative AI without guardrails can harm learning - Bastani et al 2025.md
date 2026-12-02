---
type: source
kind: paper
title: "Generative AI without guardrails can harm learning: Evidence from high school mathematics"
author: ["Bastani, Hamsa","Bastani, Osbert","Sungu, Alp","Ge, Haosen","Kabakcı, Özge","Mariman, Rei"]
issued: 2025-06-25
publisher: "Proceedings of the National Academy of Sciences"
link: "https://doi.org/10.1073/pnas.2422633122"
doi: "10.1073/pnas.2422633122"
accessed: 2026-10-19
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Human learning and metacognition with AI assistance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Generative AI without guardrails can harm learning: Evidence from high school mathematics

**Provenance.** Primary preregistered field experiment, located from the assigned question; read the published article through Europe PMC JATS, including experimental design, main results, mechanism analysis and discussion. DOI helper verified bibliography and flagged correction DOI 10.1073/pnas.2518204122. Publisher change history says the August 2025 correction updates Osbert Bastani's affiliation; estimates below come from the corrected accessible article. Earlier SSRN version, titled *Generative AI Can Harm Learning*, is the same work, not a replication.

**Who is behind it.** Penn/Wharton researchers, a mathematics teacher and an independent coauthor, working with TED Ankara Koleji. Funding: Wharton AI & Analytics Initiative, Fishman-Davidson Center and Wharton Global Initiatives. Authors declare no competing interest. They designed both tutors, making this an evaluation of their own interventions, with independent graders intended to reduce teacher bias.

## Facts

- The intervention ran in Fall 2023–2024 in one Turkish high school: "four 90-min sessions" for "nearly 1,000 students" (Experimental Design). As of Fall 2023; original field experiment in roughly fifty grade 9–11 classes, not a national sample. Students were randomly allocated to regular classrooms; honors classes are excluded from the main analysis, and treatment was assigned at class level subject to scheduling constraints. ^f1
- Each session ends with an immediate unaided outcome: "students take a closed-book, closed-laptop exam" (Experimental Design, third part). As of Fall 2023; original assessment follows assisted practice and teacher review within the same session. It is not a delayed months-long retention test. ^f2
- Assisted practice scores rose by 0.137 and 0.361 on a 0–1 scale: "GPT Base and GPT Tutor substantially increased student scores" (Main Results, paragraph preceding Table 1). As of Fall 2023; original intention-to-treat estimates. Authors express these as 48% and 127% relative improvements over control, respectively; these are relative percentages, not percentage-point gains. ^f3
- The subsequent unassisted score fell 0.054 on the 0–1 scale with GPT Base: "student performance in the GPT Base arm degraded by 0.054 (out of 1)" (Main Results, after Table 1). Authors call this a 17% relative reduction; GPT Tutor's point estimate is −0.004 and statistically indistinguishable from control. As of Fall 2023; original estimates, not a demonstrated positive learning effect of GPT Tutor. ^f4
- The instructional contrast bundles several safeguards: GPT Tutor is prompted to "provide hints to the student without directly giving them the answer" and receives correct solutions and teacher knowledge of common mistakes (Experimental Design). As of Fall 2023; original tool design, not an isolated test of withholding answers alone. ^f5
- The authors acknowledge "we focus on short-term outcomes" and say longer-term study is needed (Discussion). As of 2025 publication; original study-scope statement. ^f6

## Views

- Bastani and colleagues argue unrestricted AI can act as a crutch and reduce opportunities to learn skills needed to check AI. They recommend guardrails and more active tutoring; the positive practice/negative unaided contrast motivates that view. Their evidence concerns the tested GPT-4 tools and setting, not every GenAI deployment. ^v1

## Summary

This experiment separates producing correct answers with AI from performing related mathematics independently immediately afterward. After teacher review, classes practiced with textbooks/notes, a GPT-4 chat tutor, or a tutor additionally prompted with teacher-designed hints, correct solutions and common errors. All then sat a paper exam without resources. The primary analysis is intention-to-treat, controls for prior GPA and fixed effects, and clusters uncertainty at classroom level. The JATS Table 1 contains 2, 848 student-session observations; these are repeated observations, not unique students.

Both tools improve practice scores, particularly the safeguarded tutor. GPT Base reduces unaided exam scores by 0.054, or approximately 17% of the control mean; GPT Tutor largely removes that deficit but does not establish an exam improvement. Student perceptions are more optimistic than their measured learning. Chat-log mechanisms are suggestive: directly copying solutions and model errors may explain part of the difference, but these behaviors were not separately randomized.

The evidence is stronger for causal short-term learning effects than the named self-report surveys. Its scope remains one school, mathematics review, Fall 2023 GPT-4, and immediate closely related test problems. It does not establish persistent deterioration in general critical thinking or distinguish every contribution of the bundled safeguards.

## Key numbers

- Four 90-minute sessions; nearly 1, 000 grade 9–11 students (Experimental Design; f1).
- Practice +0.137/+0.361 on a 0–1 scale for GPT Base/Tutor; subsequent exam −0.054/−0.004 (Main Results; f3/f4).
- Table 1: 2, 848 observations per outcome; XML cell boundaries checked against the practice/exam headers. Control means 0.284 and 0.321, respectively.

## Methods and limits

Classroom assignment is constrained, and existing student-to-class allocation supplies randomness within the main non-honors sample. Immediate assessment, independent graders and objective math scoring strengthen inference. Five class sessions did not receive assigned treatment; intention-to-treat preserves assignment. Preregistered simple comparisons and later regression specification are distinguished by the authors. Attrition checks do not find differential attendance. No long-term follow-up or direct adult decision-quality measure.
