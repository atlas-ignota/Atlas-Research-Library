---
type: source
kind: "paper"
title: "Impact of AI misinformation on diagnostic accuracy and confidence calibration in novice medical students"
author: ["Teng, Da","Tan, Lihua","Cao, Qiyuan","Xia, Yanwei","Zhang, Na","Li, Jiantao","Zhao, Dan"]
issued: 2026-03-17
publisher: "npj Digital Medicine"
link: "http://dx.doi.org/10.1038/s41746-026-02547-z"
doi: "10.1038/s41746-026-02547-z"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0"
accessed: 2026-10-13
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Human oversight of AI decisions and automation bias"]
found-by: "codex-1 (imported from dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Impact of AI misinformation on diagnostic accuracy and confidence calibration in novice medical students

**Provenance.** Imported from dot. A parallel Codex reader checked two quotations and surrounding results/methods through [publisher and indexed primary text](https://www.nature.com/articles/s41746-026-02547-z); I reviewed that extraction and the draft. Metadata verified with bib. Raw data/code and their availability statements were not recovered, so the draft's claim that they were unavailable is not retained.

**Who is behind it.** Chinese clinical and engineering researchers, with public and institutional support including NSFC and Beijing/CAMS funds in [publisher disclosures](https://crossmark.crossref.org/dialog/?doi=10.1038%2Fs41746-026-02547-z). No competing interests are declared. The study concerns medical education, not patient-care effectiveness.

## Facts

- Misleading explanations produced "OR = 0.36" versus control for diagnostic accuracy (Results, Diagnostic accuracy RQ1). As of the March 2026 paper; original randomized experiment. Accuracy was 9.2% misleading, 21.0% control and 22.6% correct-explanation; the odds-ratio interval was 0.27–0.47. ^f1
- Experts "refined, and in some cases, rewrote" misleading explanations (Methods, Materials, Expert-guided refinement). As of the experiment; original stimulus construction, not naturally occurring or unassisted model error. ^f2

## Views

- Teng and coauthors recommend auditing exercises and cognitive forcing to resist plausible misinformation (Discussion). Their reasoning is the observed susceptibility of novices; neither recommended safeguard was tested, and no confidence about durable efficacy is established. ^v1

## Summary

The experiment tests how novice medical students answer diagnostic questions after receiving correct, misleading or no AI-labeled explanations. Misleading explanations reduced accuracy substantially relative to control. Correct explanations did not provide a statistically established improvement in accuracy over control in this selected question set.

The intervention is useful evidence that plausible explanations can distort novice judgments. Its construction matters: experts reviewed and sometimes rewrote the misleading material, and questions were selected for plausible distractors. Participants were instructed to use the explanations without an error warning. The experiment therefore isolates susceptibility under a deliberately strong misinformation exposure, rather than estimating the natural frequency or typical severity of model mistakes.

The authors also examine confidence using a three-point response scale. Relationships between confidence and correctness should not be read as probability calibration in a real clinical workflow. A lack of significant benefit from correct explanations likewise does not establish equivalence between correct assistance and control.

The study supports attention to how persuasive explanations affect decisions when expertise is limited. It does not establish net harm at actual deployment error rates, durable loss of skill, patient outcomes, or the effectiveness of any proposed defense. Those outcomes need interventions and follow-up designed to measure them.

## Key numbers

- 111 analyzed students, 37 per arm, answering 25 selected questions; four post-randomization exclusions.
- Accuracy 21.0% control, 9.2% misleading and 22.6% correct; misleading/control odds ratio 0.36, 95% CI 0.27–0.47: Results, RQ1; Fact 1.
- Three-point confidence scale: Methods.

## Methods and limits

Randomized educational experiment with curated material. Explanations were consistently correct or misleading within arms, unlike mixed-error real use. Selected novice participants/questions, exclusions and immediate outcomes limit transfer. No tested mitigation, delayed retention assessment or patient-care outcome.
