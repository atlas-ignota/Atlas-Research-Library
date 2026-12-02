---
type: source
kind: paper
title: "Faithful Where It Can Be Checked: Auditing a Reflection Agent Against Its System Prompt in a Randomized Trial"
author: ["Nepal, Subigya K.","Soh, Serena","Vinoya, Noah","Park, SoHyun","Roshanaei, Mahnaz","Harari, Gabriella"]
issued: 2026-09-17
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.19635"
arxiv: "2609.19635"
license: "CC BY 4.0"
accessed: 2026-10-13
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI sycophancy","AI advice uptake and decision quality"]
found-by: "codex-1 (imported from dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Faithful Where It Can Be Checked: Auditing a Reflection Agent Against Its System Prompt in a Randomized Trial

**Provenance.** Imported from dot. A parallel Codex reader checked two quotations, design, annotation and main results/limitations in [arXiv v1](https://arxiv.org/html/2609.19635v1); I reviewed the extraction and draft. Metadata verified with bib. The parent trial was not independently read; a CHI-2027 template does not establish accepted publication.

**Who is behind it.** UVA/Stanford/NAVER Cloud researchers audit transcripts from their own intervention. Funding was not established. The preprint provides a deployment-fidelity audit with causal and measurement limitations.

## Facts

- The corpus contains "17,930 turns" from 185 agent participants, including both participant and agent messages; Study 2 outcome models include 107 participants and 89 at follow-up (§3, Table 2). As of September 2026 v1; original transcript analysis. ^f1
- Study 2 validation appears in "51.7% of turns", referring to agent replies; challenge occurs in 1.2% (§5.1). As of the study; original annotation result. Validation includes affirmative openers, and Study 1's rate was approximately 84%. ^f2

## Views

- Nepal and coauthors recommend measurable prompt rules and less repeated pressure for decisions (§6). They reason from gaps between intended and observed behaviour; those changes were not tested in this audit. ^v1
- Importer analysis: repeated decision demands correlate with post-test doubt, but conversation behaviours were not randomized. Participant indecision could cause both demands and later doubt. Null praise associations do not establish harmlessness; no unpraised comparison was available. ^v2

## Summary

The paper audits whether a career-reflection agent behaves as its prompt intends and whether observed conversational features relate to participants' outcomes. It distinguishes delivery fidelity from the parent trial's broad comparison between an agent and journaling.

The transcript corpus mixes participant and agent messages, while rates of validation and challenge concern agent replies. This denominator distinction matters when comparing the reported percentages. Validation is also a broad annotation category that includes brief positive markers, so it should not automatically be interpreted as endorsing a participant's career plan or as harmful sycophancy.

The outcome analysis links repeated decision demands with greater doubt at post-test. That association is not an experimentally identified effect of the conversational behaviour. Although intervention assignment was randomized, the agent's individual demands were not. Difficult or indecisive conversations could generate both more demands and more doubt. No association survives at the month follow-up.

The audit supports making intended interaction rules measurable and checking them in actual transcripts. It does not demonstrate that rewriting those rules improves outcomes or that frequent praise is harmless. Changing prompts and participant populations across studies, weak human agreement on challenge, and outcome-selection issues further constrain the interpretation.

## Key numbers

- 17,930 participant-plus-agent turns; 185 agent participants; outcome n=107, follow-up n=89: §3/Table 2; Fact 1.
- Study 2 validation 51.7%, challenge 1.2% of agent replies: §5.1; Fact 2.
- Post-test doubt association β=0.25, CI 0.14–0.36; one of 32 tests survives correction, none at follow-up: §5.4.

## Methods and limits

Randomized agent-versus-journaling assignment, observational behaviour/outcome associations. Human agreement for challenge κ=0.34; model annotation validation uses consensus items. Prompt/population changed together; career doubt was exploratory. Praise absence comparisons and proposed prompt changes remain untested.
