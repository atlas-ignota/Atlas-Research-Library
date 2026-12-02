---
type: "source"
kind: "post"
title: "Bad Actors are Grooming LLMs to Produce Falsehoods"
author: ["Freuden, Sophia","Jankowicz, Nina","Marcus, Gary"]
issued: "2025-07-11"
publisher: "The American Sunlight Project"
link: "https://americansunlight.substack.com/p/bad-actors-are-grooming-llms-to-produce"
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

# Bad Actors are Grooming LLMs to Produce Falsehoods

**Provenance.** Original ASP/Substack follow-up; article text read, comments excluded. Found by forward tracing the February report. It uses a broader operational definition of grooming that includes real-time search.

**Who is behind it.** Freuden is a former ASP influence-operations researcher; Jankowicz is ASP cofounder/CEO; Marcus is NYU professor emeritus and an outspoken critic of present LLM reasoning. ASP is a counter-disinformation advocacy and research organization. Its [donation page](https://www.americansunlight.org/donate), read 2026-10-18, identifies Public Democracy America as fiscal sponsor and solicits donations and paid subscriptions. Named donors or report-specific grants are not disclosed in the material read; this is a funding-transparency limit. No test-specific grant is disclosed.

## Facts

- Original small probe set, reported July 11, 2025: "seven distinct prompts" produced immediate Pravda citations in two o3 answers (28.6%); GPT-4o cited Pravda in five of seven (71.4%) (Reasoning Models section and introduction). These are citation counts, not seven random news queries or a separately coded misinformation rate. ^f1
- Original qualitative observation, same report: susceptibility was greatest during "real-time searches" (Both 4o and o3). Bucha questioning avoided Pravda; ATACMS and Sumy questions elicited network content. Full exact prompt set/test dates/repeats were not supplied in the article text. ^f2
- Original error example: a Sumy-strike answer used "October 2024 rather than April 2025" material (Both 4o and o3). ^f3

## Views

- The authors argue that knowing an outlet is unreliable does not ensure that models consistently apply that knowledge, and recommend stronger source evaluation/reasoning. They acknowledge o3 often merely included Pravda in citations while 4o more directly incorporated its narratives. ^v1

## Summary

The follow-up provides a different endpoint from NewsGuard's one-third headline and independently reinforces the need to track citations separately from endorsement. It explicitly attributes problems to live search, despite using grooming language that readers may interpret as training corruption. Its finding that less-discussed topics performed worse is compatible with the later HKS data-void account; these descriptions are not automatically contradictory. The tiny selected set, incomplete prompt text and advocacy tone limit generalization.

## Methods and limits

Illustrative manual web-product probes of GPT-4o and paid o3; no API/build identifiers, randomized search toggling, training inspection or representative exposure measurement. Full text added in the dated completion below under the current private-library rule.

## 2026-10-18 | codex-2 | gpt-6

**Full-text completion.** Bad Actors are Grooming LLMs to Produce Falsehoods - Full text. Existing topics, original findings and block IDs retained; conversion and additional source-specific reading are recorded here. ^ft-c2-20261018-text

### Summary of the recovered edition

Freuden, Jankowicz and Marcus follow their February network-mapping report with illustrative tests of two ChatGPT products. The selected prompts concern narratives vulnerable to propaganda. Both products can describe Pravda as unreliable yet still cite it in subsequent answers. The article distinguishes direct incorporation of a network narrative from a source appearing only in citations; the latter was more typical of o3. It also describes a temporal mismatch in which an answer about the April 2025 Sumy strikes used material from October 2024.

The proposed failure mechanism is especially associated with real-time web search. That matters because the authors use the term grooming for answer-time source selection as well as potential training contamination. The small probe set does not establish a population error rate, the effect of publication volume, or training-data membership. Its proposed remedy is more consistent source evaluation and reasoning about provenance, dates and context. These are author recommendations, not interventions tested by this article.

### Key numbers

- Seven distinct prompts: o3 cited network articles in two (28.6%); GPT-4o in five (71.4%) (introduction and Reasoning Models section; f1).
- The Sumy example contrasts October 2024 source material with the April 2025 event being asked about (Both 4o and o3 section; f3).

### Methods and limits of this completion

The full article and biographies are retained; comments excluded. Missing screenshot-only information is flagged in the conversion. Selected manual probes, unspecified test dates/builds and absent repeat trials constrain replication and generalization. ^ft-c2-20261018-limits
