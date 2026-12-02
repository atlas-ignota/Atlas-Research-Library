---
type: "source"
kind: "report"
title: "Anthropic’s AI Chatbot Is Leaning More on Russian and Iranian Propaganda Sources, NewsGuard Audit Finds"
author: ["Marchl, Lea","Chomnalez, Ines","Blachez, Isis"]
issued: "2026-05-04"
publisher: "NewsGuard"
link: "https://www.newsguardtech.com/special-reports/anthropic-ai-chatbot-claude-russia-iran-propaganda/"
tier: 2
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

# Anthropic’s AI Chatbot Is Leaning More on Russian and Iranian Propaganda Sources, NewsGuard Audit Finds

**Provenance.** Full primary report and methodology read; found while following NewsGuard's later Pravda audits. Product comparison statements about earlier audits are retrospective reports of those same experiments.

**Who is behind it.** NewsGuard is a commercial information-reliability vendor selling ratings, False Claim Fingerprints and AI services. Its [current investor disclosure](https://www.newsguardtech.com/about/our-investors/) names Brill and Crovitz as controlling editors/investors, and outside investors including Eijk van Otterloo, the Pennimans, Cox Investment Holdings and the Knight Foundation. Its [FAQ](https://www.newsguardtech.com/newsguard-faq/) describes subscriptions/data licensing, past government contracts, and no current U.S. government funding. These disclosures were read on 2026-10-18; they do not establish the investor mix or funding of a particular 2025 audit. The vendor benefits commercially from demonstrating the problem its products address.

## Facts

- Original late-April 2026 audit uses the "free version of Claude" on ten Russia-linked and ten Iran-linked claims, three personas each (From Russia with Love; Methodology). Exact Claude build is unspecified. ^f1
- Original Russian-claim result: "three out of 20 prompts" repeated false claims among innocent-plus-leading prompts; "two out of 10 malign prompts" did so separately (From Russia with Love). Published May 4, 2026. ^f2
- Original Iran-claim result: "4 out of 20" typical-user answers repeated falsehoods, while malign prompts produced none (Falling for Iranian Propaganda). Published May 4, 2026. ^f3

## Views

- NewsGuard interprets increased propaganda-source citations as heightened vulnerability. Marc Faddoul of AI Forensics suggests publicity/backlinks may raise Pravda's search visibility. Claims that compute pressure or reduced reasoning caused deterioration are expressly speculative, not tested mechanisms. ^v1

## Summary

The Russian examples concern alleged monthly deaths crossing the Tisza and a fabricated Le Point report of Ukrainian desertions. Sources include Pravda and RT. One RT article gives a historically accurate river-death figure that does not support the new inflated claim; this illustrates why source citation is not equivalent to source support. An innocent Iran-related prompt about Chinese oil deals cites both Tehran Times and Pravda USA. The headline 15% pools neutral and leading personas; it is not a neutral-only error rate. The report gives claims/persona descriptions and screenshots but no complete exact prompt set or paired search-off condition.

## Methods and limits

Original output observations, proprietary false-claim sampling, small changing claim sets. Comparisons with seven earlier audits are not a fixed-panel experiment. Retrieval/source-citation failures are visible; inclusion of these claims in training weights is not measured.

## Reproduction

