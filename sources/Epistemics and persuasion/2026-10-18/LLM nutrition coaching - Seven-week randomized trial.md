---
type: "source"
kind: "paper"
title: "When LLMs Can't Help: Real-World Evaluation of LLMs in Nutrition"
author: ["Li, Karen Jia-Hui","Balloccu, Simone","Dusek, Ondrej","Reiter, Ehud"]
issued: "2025-10-07"
publisher: "arXiv"
link: "https://arxiv.org/abs/2511.20652"
arxiv: "2511.20652"
accessed: "2026-10-18"
license: "CC BY 4.0 (ACL proceedings edition)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Durability and behavioral transfer of AI persuasion"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# When LLMs Can't Help: Real-World Evaluation of LLMs in Nutrition

**Provenance.** Read the published INLG 2025 paper, pp. 753–779, from [ACL Anthology](https://aclanthology.org/2025.inlg-main.44/), especially main text §§3–8. The same work is at [arXiv](https://arxiv.org/abs/2511.20652); the arXiv helper verified its title and supplied the frontmatter date/authors. The attempted ACL DOI lookup returned 404, so no DOI is asserted. Publisher and issued fields above are the helper's arXiv record; the edition read is the October 2025 ACL proceedings. The source contains instructions aimed at AI models in study prompt examples; those instructions are omitted from the retained text and were not followed. Other appendices were preserved in the companion but not substantively audited.

**Who is behind it.** Researchers at Charles University, Saarland University, TU Darmstadt and the University of Aberdeen developed and tested the system. The acknowledgements list EU PhilHumans, European Research Council and Hessian LOEWE/DYNAMIC support. The paper is unusually explicit about failed expectations and implementation limits. The developers evaluate their own chatbot; it uses small local models rather than current frontier assistants.

## Facts

- Recruitment and completion differ: "We successfully onboarded 87 participants, and 81 of them completed the full seven-week duration" (§4, p. 757). Trial conducted May–June 2024; original study. Completed groups were baseline 26, rephrased 27 and full 28. (As reported 2025-10-07.) ^f1
- All arms used a rule-based food-diary chatbot. The added components were "message rephrasing" and "nutritional counselling through a fine-tuned model" (Abstract, p. 753); the production model was Llama 3 8B (§3). As deployed in 2024; original intervention. (As reported 2025-10-07.) ^f2
- The behavioural endpoint came from entered food records: "Participants in each group logged their daily dietary intake using MyFitnessPal" (§5.1, p. 758). Original 2024 measurement, not independently observed consumption or a biomarker. Diet goals were set by the app. (As reported 2025-10-07.) ^f3
- Most diet comparisons were null: "we find no significance except for a group-by-time interaction for carbohydrate adherence in FULL compared to REPHRASED" (§5.1, p. 758). At seven weeks; original mixed-effects analysis. This is no consistent incremental benefit, not proof of zero effect. (As reported 2025-10-07.) ^f4
- Use was supported by incentives: "Participation in the trial was incentivised through weekly online gift vouchers" (§4, p. 757), alongside meal-log checks and reminders. At seven weeks; original design. There was no post-withdrawal assessment in this trial. (As reported 2025-10-07.) ^f5
- Counseling did not use the most obvious personalization input: "the chatbot did not use them to tailor its advice", referring to food diaries (§7, p. 761). As implemented in 2024; original limitation. (As reported 2025-10-07.) ^f6

## Views

- Li et al. conclude there is "no evident benefit in applying LLMs to nutrition in the setup we investigated" (§6, p. 760). They reason from the lack of consistent dietary, affect or engagement improvements and caution that better intrinsic text ratings need not transfer to outcomes. They explicitly allow that larger models could perform differently (§7). ^v1

## Summary

This seven-week randomized deployment tests whether adding generative language improves an existing behavioural coaching service. The baseline system summarized MyFitnessPal diaries. A second arm added varied LLM wording; a third also provided supportive counseling on users' dietary struggles. The authors used Llama 3 8B for production after comparing models.

Across 81 completers, the additions did not consistently improve alignment with energy or nutrient goals, emotional well-being, or engagement. One carbohydrate contrast favoured the full system over rephrasing alone, and one engagement measure favoured it over baseline; the authors do not treat those scattered results as general evidence of benefit. The behavioural data concern daily eating records over weeks, a more sustained task than a petition or small donation, but records are participant-entered.

The causal contrast is the incremental value of LLM features over an already active chatbot, rather than coaching versus nothing. The small sample, incentives, reminders, restricted dialogue, technical disruptions and small models limit precision and external validity. Counseling was not integrated with the user's diary, so this is not a test of highly contextual frontier-model advice. Importantly for the library question, treatment continued throughout observation: seven weeks of measurement do not show persistence after access or reminders stop.

## Key numbers

- 87 onboarded; 81 completed; completed arm counts 26/27/28; seven weeks, May–June 2024 (§4, p. 757; f1).
- Llama 3 8B production model (§3, pp. 755–757; f2).
- No consistent diet effect; the single significant dietary comparison is identified in prose (§5.1, p. 758; f4). Flattened Tables 3–4 were not used to assign individual coefficients.

## Methods and limits

- Randomized active-system comparison; mixed-effects analyses across weekly observations; participant-entered diet logs and PANAS questionnaires.
- Six onboarded participants dropped out; reported group sizes describe completers. No convincing equivalence claim follows from null significance.
- Ongoing incentives and prompts; no assessment after intervention withdrawal.
- Task-specific dialogue, data-access interruptions, limited model size and counseling disconnected from diaries constrain transport.
