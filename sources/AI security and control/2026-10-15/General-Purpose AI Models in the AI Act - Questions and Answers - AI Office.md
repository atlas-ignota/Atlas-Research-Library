---
type: source
kind: webpage
title: "General-Purpose AI Models in the AI Act – Questions & Answers"
author: ["European AI Office"]
publisher: "European Commission, Shaping Europe's digital future"
link: "https://digital-strategy.ec.europa.eu/en/faqs/general-purpose-ai-models-ai-act-questions-answers"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["EU AI incident-reporting duties and implementation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# General-Purpose AI Models in the AI Act – Questions & Answers

**Provenance.** AI Office interpretive Q&A, found by searching the Commission site for GPAI development-phase obligations; fetched and read the introductory disclaimer and the development, model-definition and enforcement answers. Page says “Last update 9 September 2025”; no original publication date was established, so `issued` is omitted. Full page archived in the linked full text; archiving does not imply every answer was substantively checked.

**Who is behind it.** The AI Office, the administrative body implementing Commission GPAI supervision. Its introduction expressly distinguishes this Q&A from an official Commission position and from authoritative judicial interpretation. It describes the regulator's own approach, not a court ruling or independent legal opinion.

## Facts

- The Q&A disclaims official interpretive authority: “This Q&A does not constitute an official position of the Commission” (introduction). As read 2026-10-15, page last updated 2025-09-09; original administrative disclaimer. It reserves authoritative interpretation to the CJEU. ^f1
- It quotes Article 2(8)'s general exclusion, then says certain GPAI obligations “explicitly or implicitly pertain to the development phase of models intended for, but prior to, the placing on the market” (answer “Do the obligations for providers of general-purpose AI models apply in the development phase?”). Same as-of dates; original AI Office interpretation of the [Act](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2). ^f2
- Its examples are compute-threshold notification under Articles 51–52, training/testing documentation under Article 53, and systemic-risk assessment and mitigation under Article 55. The quoted statutory language includes risks “that may stem from the development (...)” (same answer, citing Article 55(1)(b)). Same as-of dates; original interpretation, quoting the Act. This answer does **not** expressly name Article 55(1)(c) incident reporting among the examples. ^f3
- “Different stages of the development of a model do not constitute different models” (answer “What are general-purpose AI models?”). Same as-of dates; original interpretation, also developed in [[Guidelines on the scope of obligations for providers of GPAI models - Commission 2025]]. ^f4

## Views

- The AI Office “expects discussions with providers of general-purpose AI models with systemic risk to start early in the development phase” (development-phase answer). Its stated reason is that advance compute planning makes threshold notification possible before training ends; no probabilistic confidence is supplied. ^v1

## Summary

This is the most direct administrative answer found to whether Article 2(8) removes all GPAI obligations during development. It says it does not: particular duties expressly or implicitly concern models being developed for eventual market placement. Notification and model documentation are obvious examples; the Office also includes systemic-risk assessment and mitigation under Article 55. That is a material qualification to Barry Scannell's categorical testing-phase statement in [[EU's AI rules face first enforcement test over lab incidents - Euronews October 2026]].

It does not explicitly identify the Article 55(1)(c) serious-incident duty as an exception to Article 2(8), discuss accidental escape, or explain when hostile interaction with a third party amounts to market placement or putting a system into service. Its reasoning supports a development-stage reading of risk obligations, but extending that reasoning to a particular incident's mandatory report remains an inference.

Read alongside the formal Commission guidelines, this establishes an existing administrative position about development-stage duties, rather than a wholly new theory invented after the summer incidents. Its legal weight is limited by its own disclaimer. A request for information, voluntary disclosure, systemic-risk notification and an Article 55(1)(c) incident report remain different events.

## Key numbers

- Articles 51–52, 53 and 55 are the development-phase examples; Article 55(1)(b) is expressly quoted. Article 55(1)(c) is not expressly discussed in that answer (^f3).
- Page update: 9 September 2025; this is not an established original publication date.

## Methods and limits

Administrative textual guidance, not an adjudicated interpretation. Relevant answers were read in the helper extraction `c9f34d2536fee2d4.txt`; the linked archive preserves the complete extracted substantive page. It does not settle territorial nexus, the particular model's lifecycle/legacy status, qualifying harm or the relationship between an accidental escape and intended-purpose testing.
