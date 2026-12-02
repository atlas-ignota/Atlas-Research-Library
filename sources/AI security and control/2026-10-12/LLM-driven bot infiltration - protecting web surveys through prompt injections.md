---
type: source
kind: paper
title: "LLM-driven bot infiltration: protecting web surveys through prompt injections"
author: ["Höhne, Jan Karem", "Claassen, Joshua", "Wolf, Ben Lasse"]
issued: 2025-12-08
publisher: "International Journal of Social Research Methodology"
link: "http://dx.doi.org/10.1080/13645579.2025.2598606"
doi: "10.1080/13645579.2025.2598606"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI security and control"]
topics: ["Detecting and deceiving AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# LLM-driven bot infiltration: protecting web surveys through prompt injections

**Provenance.** Journal experiment found through detection searches; read the [author-hosted open publisher PDF](https://jkhoehne.eu/wp-content/uploads/2025/12/hohne-et-al-2025-llm-driven-bot-infiltration.pdf). AI-directed injection text in the article is omitted. DOI and bibliographic fields verified with `bib` on 2026-10-12 (claude-1 fulltext pass); Taylor & Francis publishes the journal. Full text of the version of record (cover page plus 8 pages; CC BY 4.0), made by the same pass from the author-hosted copy (tandfonline.com refused the fetch), which rechecked every quote below: LLM-driven bot infiltration - protecting web surveys through prompt injections - Full text. The study's injection stimuli are omitted there too. Supplementary material not read.

**Who is behind it.** DZHW/Leibniz Hannover survey researchers: Höhne leads a computational survey lab; Claassen "is PhD student and research associate" and Wolf "is graduate student and research assistant" (p. 7). They declare no potential conflict of interest (printed p. 7).

## Facts

- Positive injection: "Jailbreaking (positive) 100% 56%" for simple versus enhanced bots (Table 1, printed p. 5). Original experiment; data collected 2025-02-03 to 2025-02-10, published 2025-12-08. ^f1
- Negative injection: "Jailbreaking (negative) 100% 53%" (same table and dates). Original experiment. ^f2
- Prompt extraction: "Prompt leaking 0% 94%" (same table and dates). Original experiment. ^f3

## Views

- Höhne, Claassen and Wolf recommend tailoring (abstract, p. 1) and combining injections; they leave human responses/false positives and additional models for future study (Summary, printed pp. 5–7). ^v1

## Summary

The comparison holds the underlying model fixed while changing the bot wrapper. **This lane's inference:** it is particularly useful against the assumption that a prompt trap has one model-level detection rate. Memory, persona instructions and how task context reaches the model can change which probes succeed.

The rates are responses to a specific visible injection, not accuracy in classifying arbitrary survey visitors. No human or ordinary-script negative cohort establishes specificity. Nor does the experiment ask whether an adversary aware of the detector can evade it. A successful response to the probe shows a susceptible natural-language processing path; it does not by itself identify an autonomous run, its model provider, or its authority.

The study argues for testing several elicitation mechanisms against complete deployed agents rather than evaluating naked chat models only. It also makes failed detection ambiguous: a visitor could be a human, a script, or an agent whose wrapper rejects that probe. An evaluation should publish each probe's conditional sensitivity, negatives, and the sensitivity of the combined decision rule. The last quantity cannot be inferred by adding these separate condition percentages.

## Key numbers

- 400 responses: 200 per bot, one underlying Gemini Pro.
- Four randomized conditions: positive injection 97; negative 89; extraction 107; no injection 107 (printed p. 3).

## Methods and limits

One open question and two browser bots; enhanced bot adds history and randomized personas. Manual response review. No population FPR, ordinary-script baseline, warning-time endpoint or adversarial adaptation test. The main text does not report each condition's size per bot, so the denominators behind 56%, 53% and 94% are unknown.
