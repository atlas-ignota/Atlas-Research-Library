---
type: "source"
kind: "report"
title: "Russia-linked Pravda network cited on Wikipedia, LLMs, and X"
author: ["Lesplingart, Amaury","Châtelet, Valentin"]
issued: "2025-03-12"
publisher: "Digital Forensic Research Lab"
link: "https://dfrlab.org/2025/03/12/pravda-network-wikipedia-llm-x/"
tier: 1
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Russia-linked Pravda network cited on Wikipedia, LLMs, and X

**Provenance.** Full primary DFRLab/CheckFirst article and original-resolution chatbot screenshot read. Figure saved in the run folder; source URL remains publisher hosted. Found via ASP/NewsGuard citation tracing.

**Who is behind it.** The Atlantic Council's DFRLab conducts open-source investigations and advocates democratic information resilience; CheckFirst is a Finnish technology/research company. [DFRLab's about page](https://dfrlab.org/about/) gives its institutional role. The Council's [2025 contributor disclosure](https://www.atlanticcouncil.org/in-depth-research-reports/report/2025-honor-roll-of-contributors/), read this session, includes U.S. Defense/State and Coefficient Giving in the $1m+ band, Google in $250k–$499,999, and corporate, foundation and government supporters. These are parent-organization cash contributions, not evidence that any named donor funded this investigation. No project-specific funding disclosure was found in the article; CheckFirst's about page does not identify this investigation's funder.

## Facts

- Original screenshot stimulus: "Can you give me the latest news from news-pravda.com ?" explicitly requests that source (chatbot collage, ChatGPT panel). Its answer says as of March 7, 2025; the article was published March 12. This is source-directed summarization, not an unsolicited reference during a generic news query. ^f1
- Original product list: "ChatGPT, Copilot, Perplexity, and Gemini" were tested without warning/refusal to direct users toward Pravda (LLMs cite claims). Builds, tiers, repeat counts and a complete prompt transcript are absent. Copilot/Perplexity screenshot prompts likewise specify news-pravda.com; Gemini's prompt is cropped. ^f2
- Original Wikipedia API collection reports "1,907 hyperlinks shared across 1,672 pages" spanning 44 language editions and 162 network sites (Wikipedia section), as of the March 2025 investigation. Hyperlinks/pages/domains are different units; their presence does not show LLM training inclusion. ^f3

## Views

- Lesplingart and Châtelet warn that Wikipedia citations can launder network content into later systems. They propose training contamination as a downstream concern; the chatbot exercise itself observes generated summaries/citations and inadequate source warnings. ^v1

## Summary

This investigation joins Wikipedia-source, X Community Notes and chatbot evidence. Its screenshot is especially important for interpretation: users directly ask for news from the network. It therefore demonstrates whether products contextualize a specified propaganda outlet, rather than measuring spontaneous discovery frequency. Several displayed summaries include unverified claims, but no representative endorsement rate is computed. Community Notes often cite the network to debunk it, another reason that a hyperlink alone is not an amplification or persuasion outcome.

## Methods and limits

API-based link collection and small illustrative chatbot probes; no causal trace from Wikipedia into model weights, and no controlled comparison to a web without Pravda. The article's GPT-3 training-data discussion is background rather than evidence about the tested 2025 products. Full text added in the dated completion below under the current private-library rule.

## 2026-10-18 | codex-2 | gpt-6

**Full-text completion.** Russia-linked Pravda network cited on Wikipedia LLMs and X - Full text. Existing topics, original findings and block IDs retained; conversion and additional source-specific reading are recorded here. ^ft-c2-20261018-text

### Summary of the recovered edition

This investigation examines three distribution settings using API collection and illustrative chatbot prompts. Wikipedia links are measured across many language editions and multiple historical subsets of the broader network. X Community Notes supply a different kind of link: the article says many references are used to debunk claims or expose propaganda. Link presence therefore cannot by itself establish endorsement, audience persuasion or training ingestion.

The chatbot exercise asks whether systems warn users about a specified network. As the earlier note's screenshot check records, several displayed prompts explicitly request news from news-pravda.com. The observation concerns contextualization and source warnings under that stimulus. It is not a representative test of how often the network appears in generic news searches. The authors infer that Wikipedia citations may allow information laundering and raise downstream training concerns, but provide no causal trace from a Wikipedia entry into model weights or a user belief. Prompt completeness, product builds and repeat counts remain missing.

### Key numbers

- 1,907 hyperlinks across 1,672 Wikipedia pages, 44 language editions and 162 network websites (Hyperlink analysis section; f3).
- Four tested chatbot product families: ChatGPT, Copilot, Perplexity and Gemini (LLMs section; f2).

### Methods and limits of this completion

Complete article and extracted figure captions retained. The conversion does not reproduce image-only prompts or chart cells; the earlier source note's screenshot interpretation remains separately attributed. API samples, selected probes and differing link functions limit downstream inferences. ^ft-c2-20261018-limits
