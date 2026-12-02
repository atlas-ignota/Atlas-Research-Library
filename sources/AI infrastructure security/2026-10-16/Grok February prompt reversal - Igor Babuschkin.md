---
type: "source"
kind: "post"
title: "I believe it is good that we're keeping the system prompts open"
author: ["Babuschkin, Igor"]
issued: "2025-02-23"
publisher: "X"
link: "https://x.com/ibab/status/1893778842399154463"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Serving configuration integrity and behavior incidents","Insider threats and access controls at AI organisations"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# I believe it is good that we're keeping the system prompts open

**Provenance.** Primary public reply by xAI's engineering lead, found through contemporaneous reporting and read in a checked fetch-source extraction. The related earlier [reply](https://x.com/ibab/status/1893778039634563094) returned 404; [MacRumors](https://www.macrumors.com/2025/02/25/grok-ai-hiding-misinfo-references-musk-trump/) attributes “pushed the change without asking” to that account. That authorization detail is secondary evidence here.

**Who is behind it.** Babuschkin was xAI's engineering lead; this is the responsible developer's explanation, with a reputational interest in attributing the incident to an individual rather than organizational policy. No independent internal audit accompanies it.

## Facts
- Babuschkin attributed the edit to “an employee pushed the change” (sole post, February 23, 2025). Original statement about the incident; employee identity and authorization records are not disclosed. ^f1
- He specified external discovery: “We've reverted it as soon as it was pointed out by the users.” (sole post, February 23). Original developer claim, without timestamps for insertion or reversal. ^f2
- [TechCrunch](https://techcrunch.com/2025/02/23/grok-3-appears-to-have-briefly-censored-unflattering-mentions-of-trump-and-musk/) independently could “replicate this behavior once”; recovered by February 23, 08:49 PST (publication). Original journalist test. ^f3

## Views
- Babuschkin defended exposing prompts for public verification and characterized the edit as inconsistent with xAI's values; confidence not stated. No new technical approval control was announced in this post. ^v1

## Summary
The public admission establishes a user-report-to-reversal account, not a measured detection interval. The separate user extraction is in [[Grok February source-suppression prompt - Wyatt Walls]].

## Key numbers
- Primary post: February 23, 21:43 UTC, from the fetched display, cross-checked against the post-ID timestamp in the run log. This is disclosure time, not discovery time.

## Methods and limits
No known insertion time or complete deployment log. A recovered answer does not prove every request path was clean. The inaccessible earlier reply prevents direct verification here of the specific former-OpenAI-employee description.
