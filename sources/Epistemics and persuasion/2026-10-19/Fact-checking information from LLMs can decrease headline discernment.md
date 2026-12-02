---
type: "source"
kind: "paper"
title: "Fact-checking information from large language models can decrease headline discernment"
author: ["DeVerna, Matthew R.","Yan, Harry Yaojun","Yang, Kai-Cheng","Menczer, Filippo"]
issued: "2024-12-04"
publisher: "Proceedings of the National Academy of Sciences"
link: "http://dx.doi.org/10.1073/pnas.2322823121"
doi: "10.1073/pnas.2322823121"
arxiv: "2308.10800"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
tier: 1
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted fact-checking: performance and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fact-checking information from large language models can decrease headline discernment

**Provenance.** Preregistered experiment, found from the assigned question. Read the published article through Europe PMC JATS (PMC11648662), including results, methods, limitations, and funding; DOI checked with bib. The arXiv preprint is another version of this work. Publisher and Europe PMC PDF routes failed; the retained text uses the published JATS edition.

**Who is behind it.** The authors were affiliated with Indiana University’s Observatory on Social Media, Stanford Social Media Lab and Northeastern’s Network Science Institute. Knight Foundation and Volkswagen Foundation supported the research; the authors declare no competing interest. This is academic research on an early ChatGPT snapshot, not an evaluation of current chatbot products.

## Facts

- Original experiment, published December 2024: the Results opening reports "N=2,159" U.S. participants and 40 political headlines, balanced as 20 true/20 false and by partisan favorability. Belief and sharing-intention questions were assigned to separate groups (Results; Materials and Methods). Reported as of 2024-12-04. ^f1

- Original model measurement for the fixed stimulus set: "18/20" false headlines were correctly labeled false, while only "3/20" true headlines were correctly labeled true; 4 true headlines were mislabeled false and 13 received unsure answers (Results, Accuracy of LLM Fact-Checking Information, Fig. 1B). The often quoted 90% is sensitivity on the 20 false headlines, not overall accuracy. Reported as of 2024-12-04. ^f2

- Original randomized comparison: belief discernment in the forced-LLM condition changed by "−4.50%" against control, with P=0.61 and 95% CI [−10.04%, 0.90%] (Results, Ineffectiveness of LLM Intervention). Neither LLM condition significantly improved belief or sharing discernment. Discernment is the difference between proportions of true and false headlines believed or respondents said they would share. Reported as of 2024-12-04. ^f3

- Original exploratory subgroup results: belief in true headlines wrongly labeled false fell "12.75%", while belief in false headlines receiving unsure answers increased "9.12%" under forced exposure versus control (Results, Accounting for LLM Accuracy, Fig. 2A). These are source-reported differences between proportions, not changes in observed platform sharing. Reported as of 2024-12-04. ^f4

- Original timing limitation: AI/control data were collected in "March 2023"; human-check conditions were added in "March to June 2024" (Materials and Methods, Participant Sampling). Human checks increased belief discernment by 18.06% and sharing discernment by 8.98%, but the later cohort prevents a clean contemporaneous AI-versus-human causal interpretation. Reported as of 2024-12-04. ^f5

- Original selection caveat: the opt-in versus opt-out analysis "does not allow us to identify causal effects" (Results, Opt in versus Opt Out). Choosing to reveal a check was associated with greater stated sharing of both true and false headlines; that choice was not randomized at the headline level. Reported as of 2024-12-04. ^f6

## Views

- DeVerna and colleagues argue that checker accuracy alone does not establish that a misinformation intervention helps people. They identify uncertainty wording, mistaken rejection of true stories, and novel breaking news as design problems, and propose research on trusted retrieval and fact-check formats (Discussion). They explicitly limit generalization to other models, prompts and contexts. ^v1

## Summary

The study separates a model’s classification performance from the effect of displaying its explanation. Participants saw the same fixed set of real political headlines, with no check, an always-visible ChatGPT check, an optional check, or a human-written check. They answered binary belief or hypothetical sharing questions. The prespecified average comparisons found no significant improvement from either AI condition. The title’s adverse-effect claim is supported by exploratory analyses of particular judgment types: an erroneous false verdict reduced belief in true stories, and an unsure answer increased belief in false ones. It should not be turned into a significant overall decline across all treatment conditions.

Human-written checks improved both discernment measures, largely by increasing acceptance of true stories. However, that condition was collected a year later at reviewers’ request, and source disclosure also differed: the AI checks were labeled ChatGPT-generated. The authors acknowledge the time confound. Optional-check comparisons reveal selection into viewing rather than a treatment effect of choosing to consult AI. The result is an important human-outcome study, with a small headline set and an early fixed prompt; it does not measure real-world sharing, sustained learning, Grok use, or the performance of search-enabled contemporary systems.

## Key numbers

- 2,159 participants; 40 headlines, 20 per truth category (Results opening).

- False headlines: 18/20 correctly rejected; true headlines: 3/20 correctly accepted (Fig. 1B).

- Forced-condition belief-discernment difference −4.50%, P=0.61; exploratory subgroup differences −12.75% and +9.12% (Results).

## Methods and limits

Quota-matched U.S. online sample; fixed headlines; a single main prompt; self-reported immediate outcomes; exploratory accuracy-stratified results; later human-check cohort. The experimental human checks are not a professional-fact-checker production benchmark. Preserve the paper’s percent notation while explaining that discernment is a difference of proportions.
