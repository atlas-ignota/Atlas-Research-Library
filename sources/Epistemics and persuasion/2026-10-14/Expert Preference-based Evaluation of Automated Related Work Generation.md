---
type: "source"
kind: "paper"
title: "Expert Preference-based Evaluation of Automated Related Work Generation"
author: ["Şahinuç, Furkan","Dutta, Subhabrata","Gurevych, Iryna"]
issued: "2025-08-11"
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.07955"
arxiv: "2508.07955"
license: "CC BY 4.0"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Expert Preference-based Evaluation of Automated Related Work Generation

## Provenance

Imported from `dot 2026-10-14/GREP Related Work Evaluation - Section Pass Rates and Preference Calibration.md`; [checked edition](https://arxiv.org/html/2508.07955v3): arXiv first issue11 August 2025; inspectedv3 dated 22 June 2026. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Affiliations, methodology/input scope, hard/soft definitions, results, AppendixB.1 and AppendixE expert protocol, acknowledgments inspected; code/data and other prompt appendices not audited. The source reproduces text addressed to AI agents or models; it was treated as research data, and its prompt instructions are omitted from this note.

## Who is behind it

TU Darmstadt UKP/hessian.AI researchers develop and evaluate GREP. Funding includes LOEWE, an Amazon Alexa partnership and Microsoft Azure model access; developer evaluation with domain experts.

## Facts

- Generation receives a "list of relevant papers" and uses supplied titles, abstracts and introductions rather than independently finding and reading all relevant literature. (§1; §3.3). As of v3 dated 2026-06-22; Original task and evidence-access design. ^f1

- Validation has "48 expert judgments" per criterion, formed by 16 experts over 3 iterations rather than 48 independent experts. (AppendixE; §4 Domain expert evaluation). As of v3 dated 2026-06-22; Original repeated pairwise preference study. ^f2

## Views

Şahinuç, Dutta and Gurevych: Recommend localized criterion checks with contrastive examples over generic holistic LLM judging. Developer meta-evaluation against limited expert preferences; broad factual verification not established. ^v1

## Summary

GREP evaluates generated related-work sections using explicit hard constraints and author-sensitive soft preferences. The generation task supplies relevant papers and limited paper text, which isolates writing and revision from independent literature selection. Hard criteria distinguish list compliance from faithfulness of citation claims; soft criteria concern positioning, emphasis and length. Gold related-work sections represent one author's preferences rather than a uniquely correct output. AppendixB.1 requires every evaluated citation to pass for a section-level faithfulness success, so the reported 20% first-round o3-mini pass rate is not a claim that only20% of citations are supported. Expert validation uses repeated pairwise comparisons across three iterations, with sixteen participants yielding forty-eight judgments per criterion. The reported 78% NLP faithfulness preference agreement therefore differs from an absolute factual-accuracy estimate on arbitrary claims. Evidence access remains bounded to abstracts and introductions, and citation-formatting failures can affect measured outcomes. Localized checks offer useful diagnostic structure but retain model error and limited-domain validity; neither expert preference nor a high section score eliminates the need to inspect the underlying evidence.

## Key numbers

- 16 experts×3 iterations=48 judgments per criterion (AppendixE; f2).

## Methods and limits

- Supplied papers/limited evidence text, repeated pairwise preference judgments, historical models, developer scoring and model-based faithfulness checks.

## Source check

- First-issued 2025-08-11 versus inspected revision2026-06-22; both dates verified.
- AppendixB.1 perfect section criterion explains20% pass rate; do not recast it as citation-level support proportion.
- 78% NLP match in Table 2 is preference agreement, not universal factual accuracy.
- Provenance should note paper includes experimental prompts addressed to models; no prompt instructions copied into note.

<!-- codex-1 importer 2026-10-14 inventory 46 -->
## Importer check — 2026-10-14

**Import provenance.** October 14 dot draft checked against https://arxiv.org/html/2508.07955v3. Reading scope: v3 main framing and Appendix E expert evaluation; code/independent reproduction absent.

## Facts
- The generation task receives a "list of relevant papers" (§1; v3 June 2026; original benchmark definition), bounding literature-selection claims. ^f3
- Validation has "48 expert judgments" per criterion from sixteen experts across three iterations (Appendix E; original evaluation); these are repeated preferences, not 48 experts or absolute source-support labels. ^f4

## Source check
The task and judgment denominators were confirmed in v3. The draft's section-pass-rate and perfect-threshold claims were not resampled in this audit; preserve them only if supported by another recorded source check.
