---
type: source
kind: paper
title: "Stop Automating Peer Review Without Rigorous Evaluation"
author: ["Baumann, Joachim", "Pei, Jiaxin", "Koyejo, Sanmi", "Hovy, Dirk"]
issued: 2026-05-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.03202"
accessed: "2026-10-12"
tier: 2
arxiv: "2605.03202"
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI research and scientific taste evaluations","AI-assisted peer review and scientific judgment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "arXiv.org perpetual non-exclusive license"

imported-from: "dot 2026-10-12/Stop Automating Peer Review - Rewriting Raises Scores but Diversity Measures Are Proxies.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# Stop Automating Peer Review Without Rigorous Evaluation

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Abstract, Figure4 and AppendixE.1, v2

**Who is behind it.** Named authors or publisher reporting the work described; the inspected passages provide the evidence. Additional affiliations and funding were not independently checked.

## Facts

- Across 60 papers and 24 rewrite/reviewer conditions, AI rewrite ratings rise 0.45 points on a 1–10 scale. "24 conditions" (Figure 4 caption). As of 2026-07-05. Original source account. [Source](https://arxiv.org/html/2605.03202v2). ^f1
- Manual comparison examines five randomly selected papers conditional on at least a one-point score gain. "five randomly selected papers" (Appendix E.1). As of 2026-07-05. Original source account. [Source](https://arxiv.org/html/2605.03202v2). ^f2

## Views

- The supplied draft attributes the following assessment to the named source authors: Joachim Baumann and colleagues favor rigorous evaluation before automated judgments influence scientific acceptance. The draft separates demonstrated rating susceptibility from claims about argumentative diversity or independently established scientific quality. This attribution was not resampled in this pass. [Source](https://arxiv.org/html/2605.03202v2). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

On 60 papers and 24 conditions, automated rewrites raise AI ratings by 0.45 points on a 1–10 scale. Four prompts, two rewriting models and three reviewing models were tested. Manual inspection covers five randomly selected papers conditional on gaining at least one point. Appendix E.1 reports stylistic edits plus fabricated substantive additions; this is not a blinded assessment of every rewrite. The observational corpus has 75,800 reviews, with 15,899 detector-labeled fully AI-generated. Human/AI-assisted reviews form the comparator. Author complaints validate selected suspicions, not population detector accuracy. Authors favor rigorous evaluation before automating acceptance-relevant judgment. Strong bounded evidence of score susceptibility; embedding similarity measures linguistic/semantic convergence, not directly argumentative diversity. Appendix A acknowledges that limitation and homogeneous simulation prompts. Actual acceptance prediction is not independent scientific truth, since reviews help determine acceptance. Stanford/Bocconi empirical position paper. Generalization beyond the tested venue/models remains uncertain. Textual rewriting can sometimes improve clarity, so absence of new experiments alone cannot establish zero genuine improvement.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Only the identified source passages were sampled; no code, underlying data or independent replication was checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Verified60papers/24conditions/+0.45 and conditional manual audit; no full rewrite audit.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.

## 2026-10-19 - codex-2 - gpt-6

**Provenance.** Fresh primary reading of v2 Appendix G.3 and its limitations, beyond the earlier import's reading scope. The source contains experimental prompts aimed at models; those instructions are omitted from this addition. [Source](https://arxiv.org/html/2605.03202v2).

### Facts

- Original ICLR 2026 complaint analysis searches 159,775 author comments across 19,490 submissions using keyword filtering, LLM classification and manual candidate verification, finding 58 specific-review accusations: "58 cases" (G.3). Of those, Pangram labels 50/58 (86.2%) fully generated and 2/58 (3.4%) fully human. As of v2, 2026-07-05. ^f20261019c2-1
- The authors report hallucinated-citation complaints, including "one case in which the reviewer admitted using ChatGPT" (G.3). Original analysis of author reports, same edition; individual paper/review pairs were not reaudited in this run. ^f20261019c2-2

### Views and limits

- Authors call the complaint agreement corroboration, while conceding "author accusations are not perfect ground truth" (G.3). A selected complaint sample cannot estimate population false-positive rates, sensitivity or factual-error prevalence. ^v20261019c2-1

