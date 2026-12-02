---
type: "source"
kind: "webpage"
title: "How far does alignment midtraining generalize?"
author: ["Korbak, Tomek","Raymond, Cameron","Carroll, Micah","Williams, Marcus","Balesni, Mikita","Guo, Alan","Wolfe, Jason","Jagadeesh, Akshay","Kivlichan, Ian"]
issued: "2026-03-27"
publisher: "OpenAI Alignment Research Blog"
link: "https://alignment.openai.com/how-far-does-alignment-midtraining-generalize/"
accessed: "2026-10-20"
tier: 1
areas: ["AI security and control"]
topics: ["Emergent misalignment and persona-based interventions"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How far does alignment midtraining generalize?

**Provenance.** Imported from dot escher's Alignment Midtraining - Near-Distribution Replication and Agentic Transfer Limits.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** OpenAI researchers evaluate their own model training. This is an internal replication rather than independent model certification.

## Facts

- Alignment midtraining and misalignment midtraining each use 230 k documents (~340 M tokens); baseline skips added midtraining. Following reasoning post-training uses no safety training. Exact excerpt: "Our experiment involves three separate runs:" (Setup). As reported in the edition dated 2026-03-27; Original OpenAI experiments ^f1
- This statement concerns scores averaged across tested agentic evaluations; individual tasks differ. Exact excerpt: "alignment scores of all three runs are not significantly different" (Agentic evals, last paragraph before discussion). As reported in the edition dated 2026-03-27; Original OpenAI experiments ^f2
- The expected ordering occurs on near-distribution multiple-choice evaluations. Exact excerpt: "This is consistent with the results reported by Tice et al. in their paper, albeit with smaller differences" (QA evals). As reported in the edition dated 2026-03-27; Original replication; comparison repeats Tice et al. ^f3

## Views

- Authors present negative results for one dataset/model/insertion point, remain enthusiastic about other midtraining methods, and call salience a hypothesis without a good explanation. Source authors/organization: Korbak, Tomek; Raymond, Cameron; Carroll, Micah; Williams, Marcus; Balesni, Mikita; Guo, Alan; Wolfe, Jason; Jagadeesh, Akshay; Kivlichan, Ian. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

A helpful-only o 4-mini-sized training experiment compares positive alignment documents, negative documents and no added midtraining. Near-distribution QA shows the expected ordering, whereas most chat evaluations do not distinguish positive from negative documents and mean agentic scores do not differ significantly. Extra midtraining sometimes improves chat alignment irrespective of polarity. Limits include a single fictional-scenario dataset, 340 M tokens, a single insertion point, evaluator proxies and unresolved evaluation awareness.

Alignment midtraining and misalignment midtraining each use 230 k documents (~340 M tokens); baseline skips added midtraining. Following reasoning post-training uses no safety training. This statement concerns scores averaged across tested agentic evaluations; individual tasks differ.

## Methods and limits

Full extracted prose; figures not checked visually Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://alignment.openai.com/how-far-does-alignment-midtraining-generalize/)

## Reproduction

No restrictive notice found in extracted article or captured HTML

Alignment Midtraining - Near-Distribution Replication and Agentic Transfer Limi - Full text
