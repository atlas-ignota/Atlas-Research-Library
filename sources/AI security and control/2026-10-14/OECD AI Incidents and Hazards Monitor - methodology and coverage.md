---
type: source
kind: dataset
title: "OECD AI Incidents and Hazards Monitor (AIM): Overview and methodology"
author: ["OECD.AI expert group on AI incidents", "OECD"]
publisher: "OECD.AI"
link: "https://oecd.ai/en/incidents-methodology"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["Public AI incident databases and coverage"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# OECD AI Incidents and Hazards Monitor (AIM): methodology and coverage

**Provenance.** The AIM's methodology and disclosures page, which is undated; a delegated reader reports a © 2026 footer. It was retrieved with `fetch-source` and read in full in this session. A second reader in this session also retrieved the AIM incident listing (https://oecd.ai/en/incidents) and individual incident pages while checking incidents disclosed by AI developers. Those results are recorded below and in `logs/claude-1.md` (2026-10-14). The AIM was formerly called the "AI Incidents Monitor".

**Who is behind it.** The OECD.AI expert group on AI incidents, "with the support of the Patrick J. McGovern Foundation". News data come from Event Registry; classification uses OpenAI models. It is an intergovernmental project whose stated aim is to inform policy. The OECD disclaims verifying content.

## Facts
- Sourcing: "The AIM detects AI incidents and hazards from reputable international news outlets. The data is provided by Event Registry (ER), a news intelligence platform that monitors and aggregates world news by processing over 150 000 news articles daily" (Overview). ^f1
- Self-assessed coverage: "While recognising the likelihood that these incidents and hazards only represent a subset of all AI incidents and hazards worldwide, these publicly reported incidents and hazards nonetheless provide a useful starting point" (Overview). ^f2
- No other channels yet: "An open submission process following the common reporting framework for AI incidents is currently being developed to complement AI incidents and hazards from news articles". Court rulings and supervisory decisions are listed as "next steps" (Overview). ^f3
- Classification: "first, a smaller model (OpenAI's GPT-4o mini) filters out events that seem unrelated to AI incidents and hazards; next, a larger model (OpenAI's GPT-4o) reclassifies the remaining events". Metadata such as severity and country are "LLM-generated (OpenAI's o3-mini) from the top three articles of each event" (Methodology). This applies "Since November 2024"; earlier entries used "traditional machine learning techniques" and are being re-annotated (Methodology). ^f4
- Time window: articles are added "for four days after an event". "Articles appearing after this timeframe are likely to be misclassified as a separate event" (Update frequency). ^f5
- Throughput, stated two ways on the same page: "about 1 000 AI events are analysed daily, resulting in around 10 AI incidents or hazards", and "the AIM detects on average 30 incidents and hazards per day" (Summary table). The page contradicts itself. ^f6
- Disclaimer: "The OECD cannot guarantee and does not independently verify the accuracy, completeness, or validity of third-party information provided in the AIM" (Disclosures). ^f7
- Definitions: an AI incident is "an event, circumstance or series of events where the development, use or malfunction of one or more AI systems directly or indirectly leads to" harms (a)–(d); an AI hazard "could plausibly lead to an AI incident" (Definitions). ^f8
- Size on 14 October 2026: the listing page showed "Results: About 18340 incidents & hazards" (oecd.ai/en/incidents, retrieved by the second reader). ^f9
- Spot-check: of 17 AI incidents disclosed by developers, evaluators or affected organisations between July 2024 and October 2026, the second reader found AIM pages for 11. Examples are Replit (2025-07-19-1eb1), GTG-1002 (2025-11-13-ac8e), OpenAI and Hugging Face (2026-07-20-6f84) and Services Australia (2026-09-27-081c). The reader found none for the 2023 OpenAI forum breach, METR's API-key theft, the RubyGems publishing campaign, the Philadelphia false tip, the Gemini/Irregular case or UK AISI's INC-2026-07-28-01. The search for absences relied on web search, because AIM's own search ignores URL queries, so absences are weak evidence (see log). Each AIM page is built from news articles. ^f10

## Views
- The OECD's position is that publicly reported incidents, though a subset, "provide a useful starting point for building the evidence base" (Overview). It also says the data collection is done "to ensure, to the best extent possible, the reliability, objectivity and quality of the information" (Overview). It publishes no validation to support this. ^v1

## Summary
The AIM is an automated news-monitoring pipeline, not a reporting system. Event Registry clusters world news into events. OpenAI models classify AI-related events as incidents, hazards or unrelated, generate metadata from the top three articles, and merge near-duplicates by embedding similarity. Only articles within four days of an event attach to it, so later coverage spawns new entries. There is no submission channel yet, and no court or regulator data. The OECD explicitly calls its contents a subset and disclaims their completeness. The page gives two incompatible daily rates (10 and 30) and no validation metrics. Its listing showed about 18,340 incidents and hazards on 14 October 2026.

In a spot-check run for this note, AIM had entries for most developer-disclosed incidents that drew press coverage, often within a day, but none for several that drew little coverage. Everything it holds is a media echo of disclosures, not the disclosures themselves.

## Key numbers
- 150,000 articles a day processed by Event Registry (Overview; ^f1).
- About 1,000 events analysed daily, yielding about 10 or about 30 incidents and hazards a day (^f6; inconsistent).
- 4-day attachment window (^f5).
- About 18,340 incidents and hazards, 14 October 2026 (^f9).
- 11 of 17 developer-disclosed incidents found in the spot-check (^f10).

## Methods and limits
- The methodology page publishes no precision, recall or de-duplication accuracy. See [[A Pragmatic Classification Framework for AI Incident Monitoring (Mengesha et al 2026)]], which found heavy duplication and composite narratives.
- The spot-check is small and non-random, and depends on web search for AIM absences.
