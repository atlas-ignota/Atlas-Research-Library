---
type: "source"
kind: "paper"
title: "AI-Wrapped: Participatory, Privacy-Preserving Measurement of Longitudinal LLM Use In-the-Wild"
author: ["Fang, Cathy Mengying","Karny, Sheer","Archiwaranguprok, Chayapatr","Samaradivakara, Yasith","Pataranutaporn, Pat","Maes, Pattie"]
issued: "2026-02-20"
publisher: "arXiv"
link: "https://arxiv.org/html/2602.18415v1"
arxiv: "2602.18415"
license: "CC BY-NC-SA 4.0"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Observed LLM use, conversational steering and memory"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI-Wrapped: Participatory, Privacy-Preserving Measurement of Longitudinal LLM Use In-the-Wild

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Pinned v1 abstract, §§3–4, limitations and Appendix A methods inspected; plot values and raw records not audited. Model-directed prompt text was read as research data and is omitted from note.

**Provenance.** MIT prototype workshop preprint v 1; original methods and limitations checked. Contains instructions addressed to models; those instructions are omitted here.

**Who is behind it.** MIT Media Lab authors evaluate their own data-contribution and feedback workflow. Prototype developers have incentives to demonstrate useful insights; safety classifiers are not independently validated here.

## Facts
- The deployment has 82 US adults and 48,495 conversations; "72% under 35" describes its young-skewing sample (§4; 2026-02-20 v 1; original deployment). ^f1
- Authors say "only the resulting analysis was retained" after API processing under a zero-retention agreement (§3; same edition; original reported data-handling procedure, not an independent privacy audit). ^f2

## Views
- Fang and colleagues favor participant-controlled exports and personalized feedback as independent measurement infrastructure; they acknowledge self-selection, stylized interpretation and missing classifier validation. ^v1

## Summary
AI-Wrapped combines voluntary chat-history contribution with a personalized report that gives participants immediate feedback. The prototype analyzes historical user messages and summarizes topics, communication style and potential risk patterns. Its methods require a fixed number of negative items for each user before clustering them, which materially changes how reported flag prevalence should be interpreted. The deployment's small, self-selected and demographically skewed sample also limits population claims. Privacy protections are described by the developers rather than established through an independent audit.

Library inference: generating an engaging psychological profile is different from detecting harm with a calibrated measurement instrument. A requirement to supply negative patterns can produce labels even where evidence is weak or context is missing. Analyzing user messages without assistant replies can further obscure what the interaction accomplished. Full-year aggregation cannot establish whether growing use preceded dependence or followed an existing need for support. Validation should therefore examine false positives, disagreement with human reviewers and the participant-facing effects of receiving a profile. Recruitment and donation refusal also matter, since people most worried about privacy may be systematically absent. These are proposed evaluation requirements, not new findings of this prototype. The source is useful for designing participatory measurement and identifying its failure modes, while its prevalence estimates should not be reused as rates of actual harm, clinical dependence or welfare loss.

## Key numbers
- 82 participants; 48,495 conversations; 72% under 35 (§4).

## Methods and limits
- Social-media self-selection, user-only inputs, 400-character truncation, annual aggregation and fixed negative-item generation; unvalidated profiles and no causal dependence estimate.

## Import check — current inbox, 2026-10-14

Two draft fact quotations were rechecked in their original context; the exact sampled passages and extraction paths are recorded in the current importer receipt. Primary original retrieved and checked at the two quoted draft passages; additional draft claims were not all independently re-audited. The existing Facts, attribution and evidence limits remain the basis of this note; this check does not independently reproduce the study.
