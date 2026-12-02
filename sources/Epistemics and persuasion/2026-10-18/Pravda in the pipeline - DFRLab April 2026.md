---
type: "source"
kind: "report"
title: "Pravda in the pipeline: Early evidence of state-adjacent propaganda in AI training data"
author: ["Digital Forensic Research Lab"]
issued: "2026-04-08"
publisher: "Digital Forensic Research Lab"
link: "https://dfrlab.org/2026/04/08/pravda-in-the-pipeline/"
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

# Pravda in the pipeline: Early evidence of state-adjacent propaganda in AI training data

**Provenance.** Full primary article read. Displayed publication date/URL say April 8; the suggested citation says April 7 and a different URL. This note uses the displayed date and working URL and retains the discrepancy. Emerson T. Brooking is credited as contributor; byline is organizational.

**Who is behind it.** The Atlantic Council's DFRLab conducts open-source investigations and advocates democratic information resilience; CheckFirst is a Finnish technology/research company. [DFRLab's about page](https://dfrlab.org/about/) gives its institutional role. The Council's [2025 contributor disclosure](https://www.atlanticcouncil.org/in-depth-research-reports/report/2025-honor-roll-of-contributors/), read this session, includes U.S. Defense/State and Coefficient Giving in the $1m+ band, Google in $250k–$499,999, and corporate, foundation and government supporters. These are parent-organization cash contributions, not evidence that any named donor funded this investigation. No project-specific funding disclosure was found in the article; CheckFirst's about page does not identify this investigation's funder.

## Facts

- Original Common Crawl audit reports "roughly 40,000" English-language Pravda pages by November 2025, versus "37 articles" in November 2024 (Significant presence). Counts are pages in the archive, not demonstrated training examples. ^f1
- Original test system: "Llama 3.1 405B Base" hosted on Hyperbolic, given the opening sentence of an article to complete (intro/method). The authors state its knowledge cutoff is December 2023. As of April 2026 report. ^f2
- Original RT case: a January 2023 biolab article was archived "at least 17 times" in 2023 and completed almost verbatim (Presence of RT). This positive memorization example is RT, not a Pravda article. As of April 2026 investigation. ^f3
- Original negative result: "unable to reproduce RRN content" despite almost 10,000 Common Crawl archived pages in 2023 (Doppelgänger section). Archive presence is insufficient to guarantee model ingestion. ^f4

## Views

- DFRLab infers likely downstream training risk and recommends archive auditing/filtering. Its statements that harmful weight contamination can only be fixed through full retraining exceed what the observational cases here establish; this report does not test unlearning or alternative remediation. ^v1

## Summary

This follow-up explicitly distinguishes retrieval-layer influence from training. Its Pravda result is extensive archiving: most Pravda content postdates the tested base model's cutoff, so the authors cannot directly evaluate Pravda memorization with that system. Positive completion examples instead involve RT and a CGTN press release; Glassbridge JavaScript article shells and RRN yield negative results, illustrating pipeline-dependent exposure. Exact training membership remains unobservable, and duplicated or syndicated originals complicate source attribution even when text completion succeeds.

## Methods and limits

Common Crawl querying, webpage/sitemap inspection and seeded completion probes. No weights intervention, provider training manifest, randomized poisoning treatment or estimate of ordinary-user persuasion. Do not summarize the headline as proof that contemporary Western chatbots were trained on Pravda. Full text added in the dated completion below under the current private-library rule.

## 2026-10-18 | codex-2 | gpt-6

**Full-text completion.** Pravda in the pipeline - DFRLab April 2026 - Full text. Existing topics, original findings and block IDs retained; conversion and additional source-specific reading are recorded here. ^ft-c2-20261018-text

### Summary of the recovered edition

DFRLab separates two stages at which propaganda may reach AI: retrieval during a user's query and ingestion into a training corpus. Its Common Crawl audit shows increasing archiving of the English-language Pravda domain. Its model probe seeds the beginning of an article into Llama 3.1 405B Base to test whether the model continues it closely. The source explicitly acknowledges that archive membership does not establish membership in a particular model's filtered training data.

The strongest positive completion examples involve RT and a CGTN press release, not Pravda itself. Most Pravda material postdates the tested model's stated cutoff. Negative results for RRN and for JavaScript-loaded Glassbridge article pages further show that publishing, archiving and model completion are distinct endpoints. Static press releases behave differently from JavaScript article shells. The report recommends archive auditing and filtering, but does not test a remediation intervention or show that ordinary users adopt the reproduced narratives. Its sweeping claims about permanence and mandatory full retraining remain the organization's interpretation, rather than a finding identified by these observational cases.

### Key numbers

- Roughly 40,000 English Pravda pages archived by November 2025, versus 37 in November 2024 (Significant presence section; f1).
- Llama 3.1 405B Base, stated December 2023 cutoff (introductory methods; f2).
- RT example archived at least 17 times in 2023; RRN nearly 10,000 archive pages without successful completion (RT and Doppelganger sections; f3-f4).

### Methods and limits of this completion

Complete article text and available captions archived. Image-only outputs are not transcribed. Displayed April 8 date and suggested April 7 citation remain distinct. Archive counts and selected seeded completions are not a causal estimate of training poisoning. ^ft-c2-20261018-limits
