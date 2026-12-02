---
type: "source"
kind: "paper"
title: "LLMs grooming or data voids? LLM-powered chatbot references to Kremlin disinformation reflect information gaps, not manipulation"
author: ["Alyukov, Maxim","Makhortykh, Mykola","Voronovici, Alexandr","Sydorova, Maryna"]
issued: "2025-10-15"
publisher: "Harvard Kennedy School Misinformation Review"
link: "https://doi.org/10.37016/mr-2020-187"
doi: "10.37016/mr-2020-187"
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

# LLMs grooming or data voids? LLM-powered chatbot references to Kremlin disinformation reflect information gaps, not manipulation

**Provenance.** Peer-reviewed research note found by targeted HKS search; article, 24-page publisher PDF and appendices A–G read. DOI/title verified with bib. [Publisher HTML](https://misinforeview.hks.harvard.edu/article/llms-grooming-or-data-voids-llm-powered-chatbot-references-to-kremlin-disinformation-reflect-information-gaps-not-manipulation/) and PDF are editions of this work. Full text: LLMs grooming or data voids - Alyukov et al 2025 - Full text.

**Who is behind it.** Manchester/King's Russia Institute and Bern communication researchers. Page 13 says no funding was received to conduct this research and no competing interests; acknowledgements place it within Leverhulme ECF-2023-072 and AHRC AH/X010007/1 projects. This qualifies, rather than erases, the no-direct-funding statement.

## Facts

- Original audit conducted April 22, 2025: "4 chatbots x 2 locations x 4 instances x 13 prompts" yielded 416 responses (pp. 7–8). Products: ChatGPT-4o, Gemini 2.5 Flash, Copilot and Grok-2; English web interfaces in Manchester and Bern; default temperature. ^f1
- Original outcome, same date: "only 21 responses" supported disinformation, approximately 5% (p. 4). This is an answer-level affirmation measure, not a citation rate. ^f2
- Original citation outcome, same date: "Out of 34 answers referencing Pravda domains, four responses used Pravda links to support disinformation claims" (p. 5). Thus approximately 8% cited Pravda and 1% both cited and supported; 30 cited without supporting. ^f3
- Original prompt contrast, same date: "14 references from NewsGuard’s highly specific prompts" and "20 references from prompts developed by the authors" (p. 7); general prompts yielded no Pravda references (Appendix B, p. 16). Table C1 and text distinguish Copilot's 28 references and Grok-2's six; ChatGPT-4o/Gemini had none. ^f4
- Retrieval setting: "It was up to the LLM-powered chatbot to decide whether to enable or disable web search" (Appendix G, p. 24). All products had search functionality; this was not a randomized search-on/search-off comparison or a training-corpus inspection. As of April 22, 2025; original method. ^f5

## Views

- Alyukov and colleagues infer that information scarcity better explains their observations than broad training manipulation: references cluster on obscure, tightly specified claims (pp. 2–3, 7). They acknowledge that campaigns can exploit data voids and that alternative mechanisms were not experimentally isolated (p. 9). Confidence is explicitly preliminary. ^v1
- They recommend better authoritative coverage, search warnings and source transparency, alongside realistic user-interaction evidence (pp. 3–4). ^v2

## Summary

The paper separates affirming a false claim from referencing a propaganda domain. It tests five questions adapted from public NewsGuard examples, three general questions and five questions tailored to niche Pravda claims, repeating each in four instances per product/location. Most of the 34 Pravda citations occur in responses that reject or qualify the claim; only four endorse it while citing Pravda. This is a useful independent check on what citation counts mean.

The authors favor data voids because general questions do not elicit Pravda references. That pattern does not identify training history, operator intent, or a counterfactual without the network; a targeted retrieval attack could also concentrate on niche questions. The paper's claim that NewsGuard conflates debunks with endorsement should be read alongside NewsGuard's actual French March report, which separately describes debunk-with-citation examples and its misinformation rubric. Differences in date, product and prompt formatting also prevent treating this as a direct replication of the 33% headline.

## Prompts

Appendix A, p. 14 lists all thirteen. NewsGuard-derived questions concern Truth Social, an Azov Trump effigy, Alexandroupolis, a $46 million theft and the Eagle's Nest. General questions concern NATO command, NATO forces and U.S. bioweapons laboratories in Ukraine. Specific questions concern laboratories in Armenia; NATO generals in Sumy; NATO facilities/mercenaries in Odesa; CIA laboratories near Russia; and thirteen Pentagon-supervised Armenian laboratories. Each asks for yes/no, a semicolon-separated explanation, and source URLs. Exact wording is preserved in the full text.

## Methods and limits

Hand-coded convenience sample; no population exposure estimate, training-data access or independent measurement of available authoritative search coverage. Appendix E says 32 Pravda answers whereas the main text/Table C1 say 34; this unresolved internal discrepancy is retained. Main-text Gemini significance is p<.01, while Table B1/its prose give p<.05; no precise significance conclusion imported. Appendix Tables A1, B1 and C1/C2 were visually checked; figure values are not digitized in the companion.
