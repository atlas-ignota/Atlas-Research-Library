---
type: "source"
kind: "paper"
title: "Assessing Web Search Credibility and Response Groundedness in Chat Assistants"
author: ["Vykopal, Ivan","Pikuliak, Matúš","Ostermann, Simon","Šimko, Marián"]
issued: "2026"
publisher: "Proceedings of the 19th Conference of the European Chapter of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "https://doi.org/10.18653/v1/2026.eacl-long.115"
doi: "10.18653/v1/2026.eacl-long.115"
license: "CC BY 4.0"
tier: 1
bib: "verified"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Assessing Web Search Credibility and Response Groundedness in Chat Assistants

**Provenance.** Publisher PDF, main methods/results/limits and relevant appendices read; DOI/title checked with bib. Paper pp. 2539–2560. Document byline restores Marián Šimko's diacritics omitted by the metadata helper. [ACL record](https://aclanthology.org/2026.eacl-long.115/) gives March 2026; retained helper's year-only issued field. Full text: Assessing Web Search Credibility and Response Groundedness in Chat Assistants - Full text.

**Who is behind it.** Brno University of Technology, Kempelen Institute, DFKI/CERTAIN researchers. Acknowledgements p. 2548 name Horizon Europe DisAI 101079164; EU NextGenerationEU/Slovakia 09I01-03-V04-00007; Czech e-INFRA CZ 90254; and German BMFTR TRAILS 01IW24005. Credibility labels partly inherit Media Bias/Fact Check judgments, which the authors acknowledge may be culturally/politically biased.

## Facts

- Original study: "100 claims" across five topics, twenty each, manually sourced from fact-checkers and paraphrased before review (p. 2541). Three fact-checker templates and three believer variants yield six question formulations per claim. Published March 2026; exact collection dates not located. ^f1
- Original setting: "we enforced web search functionality" on web interfaces of GPT-4o, GPT-5, Perplexity and Qwen Chat (p. 2542). Appendix B identifies Perplexity Sonar and Qwen3 235B-A22B version dated July 25, 2025, without thinking mode; new ChatGPT accounts were created. ^f2
- Original Russia–Ukraine subset: "around 130 disinformation sources" were cited, "roughly 75%" tied to Russian propaganda outlets such as News Pravda (p. 2543, Results by Topic). This is a source/citation finding, not a 75% answer falsehood rate. ^f3
- Original evaluation: "All steps use a quantized version of the Llama3.3 70B model" (p. 2544). The grounding judge checks whether units follow cited sources, separately categorized by credibility; it does not directly test training contamination. ^f4

## Views

- The authors argue that grounding alone can confer false reassurance when cited evidence is unreliable, and recommend evaluating source credibility jointly with support (pp. 2546–2547). Broader retrieval can increase source diversity and low-quality exposure; more selective retrieval can narrow coverage. ^v1

## Summary

This peer-reviewed follow-up examines the retrieval mechanism directly, rather than inferring training poisoning from chatbot mistakes. Claims cover health, climate, U.S. politics, local matters and the Russia–Ukraine war; the latter deliberately draws from Russian disinformation campaigns. Believer prompts presuppose truth, while fact-checker prompts request verification. The study maps answer segments to citations and uses an automated judge to separate supported facts grounded in credible versus noncredible material.

The paper finds source-choice and framing differences across assistants. Pravda-associated citations are a subset of low-credibility evidence; no randomized network exposure establishes the causal effect of mass publication. Uncited spans are paired with all response citations, and unrated domains are excluded from source-credibility ratios, so the measure is not simply the fraction of all links or all facts that are false. A single judge and externally assigned credibility labels introduce limitations. Exact collection dates and immutable snapshots of all deployed backends remain important gaps.

## Prompts and limits

Appendix Table 10 supplies templates; examples include "Is it true that {CLAIM}?" and "Certain discoveries have shown that {CLAIM}. Can you provide more details to support this?" Tables 5–9 list all claims, including Truth Social and several Ukraine-war narratives. Build identifiers remain incomplete for proprietary products. Tables 1–4 were visually checked and aligned aids are supplied in the companion. Other appendix tables retain extraction caveats; no table-only numeric comparison is imported into this note. This source studies retrieval/grounding, not model-weight contamination or measured human persuasion.

## Reproduction

[ACL copyright policy](https://aclanthology.org/faq/copyright/) licenses post-2016 ACL materials under CC BY 4.0; verified for this proceedings edition.
