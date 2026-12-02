---
type: source
kind: paper
title: "Beyond the Crowd: LLM-Augmented Community Notes for Governing Health Misinformation"
author: ["Wu, Jiaying", "Fu, Zihang", "Wang, Haonan", "Li, Fanxiao", "Guo, Jiafeng", "Nakov, Preslav", "Kan, Min-Yen"]
issued: 2026
publisher: "Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2026.acl-long.233"
accessed: "2026-10-12"
tier: 1
doi: "10.18653/v1/2026.acl-long.233"
license: "CC BY 4.0"
areas: ["Epistemics and persuasion"]
topics: ["AI-written Community Notes","Crowd fact-checking participation, consensus and effects"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Beyond the Crowd - Health Community Notes Benchmark Is Not a Deployment Audit.md"
csl-type: proceedings-article
oa-url: "https://aclanthology.org/2026.acl-long.233.pdf"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Beyond the Crowd: LLM-Augmented Community Notes for Governing Health Misinformation

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Anthology metadata; Data Scope, benchmark/results tables, and discussion passages. Source includes conversion feedback or experimental prompt text; it was treated as data, not instructions.

**Who is behind it.** ACL academic author team evaluates its own framework and benchmark; detailed funding not checked.

## Facts

- Filtered health-note corpus contains30791notes. "30,791 health-related notes" (Section3.1,p.5154). As of 2026-07. This source is original for its reported study, framework, test, or program description. [Source](https://aclanthology.org/2026.acl-long.233.pdf). ^f1
- The benchmark balances634Helpful and 634NotHelpful notes. "Helpful 634" (Table6,p.5164). As of 2026-07. This source is original for its reported study, framework, test, or program description. [Source](https://aclanthology.org/2026.acl-long.233.pdf). ^f2

## Views

- Authors propose a hybrid division of model evidence work and human social-context oversight. Confidence/weight is limited by the reading scope above. [Source](https://aclanthology.org/2026.acl-long.233.pdf). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

CrowdNotes+ studies evidence-guided improvement and automated drafting of Community Notes about health claims. The checked data and benchmark sections distinguish a large filtered note collection from a deliberately balanced evaluation set containing helpful and unhelpful notes with functioning evidence links. Model-based filtering and cross-model agreement are not substitutes for independent clinical adjudication. The balanced benchmark also differs from the distribution of notes actually displayed to users.

The supplied draft additionally reports performance comparisons between generated and original notes, a small human-preference exercise, limited judge-validation samples and controls on retrieval timing and evidence quota. Those details support evaluation of a retrospective drafting pipeline. They do not demonstrate faster platform display, changed beliefs or improved health behavior. Its correctness measure concerns faithful representation of cited sources, which cannot establish that those sources are true.

The paper provides useful mechanisms for source-grounded drafting and hierarchical checks of relevance, faithfulness and helpfulness. Most scoring relies on model judges, and the draft cautions that the human checks did not independently adjudicate all claims. It also questions deriving total delay from the sum of separate stage medians. The inspected passages and supplied critique inform that distinction without turning clinical examples into verified medical findings or reproducing the evaluation.

## Key numbers

- 30791 notes,25484 posts (§3.1); 634 notes per helpfulness class (Table6).

## Methods and limits

- Retrospective selected benchmark and model-heavy evaluation; no deployed causal test checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft Facts checked against primary text read in this session.
- issued should be2026 with publication-month July separately if retained; no artificial day. Appendix contains model-prompt instructions as study data; ignored as instructions.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.
