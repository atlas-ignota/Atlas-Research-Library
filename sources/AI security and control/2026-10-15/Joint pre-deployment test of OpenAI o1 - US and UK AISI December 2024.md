---
type: source
kind: report
title: "US AISI and UK AISI Joint Pre-Deployment Test: OpenAI o1, December 2024"
author: ["US AI Safety Institute", "UK AI Safety Institute"]
issued: 2024-12-18
publisher: "NIST and Department for Science, Innovation and Technology"
link: "https://www.nist.gov/system/files/documents/2024/12/18/US_UK_AI%20Safety%20Institute_%20December_Publication-OpenAIo1.pdf"
tier: 1
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["External access to frontier AI models and usage data"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Joint pre-deployment test of OpenAI o1

**Provenance.** Joint government technical report, found from the [December 18 NIST announcement](https://www.nist.gov/news-events/news/2024/12/pre-deployment-evaluation-openais-o1-model); the cover itself says December 2024. Read introduction, disclaimer and methodology, also checked by a delegated reader. [UK PDF edition](https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6763fac97cd22a9484ac3c37_o1_uk_us_december_publication_final.pdf). Full text: Joint pre-deployment test of OpenAI o1 - US and UK AISI December 2024 - Full text.

**Who is behind it.** US and UK government evaluation institutes, reporting their own experiments with privileged developer cooperation. This is neither the access contract nor an independent audit of the institutes. They disclaim endorsement and release certification.

## Facts

- Target was a version of o1 “released on Dec 5, 2024” (§2.2, p. 2), assessed before deployment. Reference models include o1-preview, Sonnet variants and GPT-4o; their inclusion does not establish separate pre-release access. Original procedural account, December 2024. ^f1
- Access was a “limited period” before public release (§2.1, pp. 1–2). Initial findings reached OpenAI before release (§1, p. 1); access dates and duration are not supplied. Same date; original account. ^f2
- Tested o1 “did not have the full set of mitigations” planned for public deployment (§1.1.1, p. 1). This is a version limitation, not a published finding that the final safeguards passed. Same date; original account. ^f3
- To accommodate early tool-call and formatting failures, the institutes adapted their agents, including “adjusting prompts and introducing simple mechanisms to recover from errors” (§1.1.1, p. 1). This is evaluator scaffolding, not an attributed OpenAI fix. Same date; original methods. ^f4
- The agent setup used a “tool use or function calling API” (§2.3, p. 3), with tools in Docker environments. These passages do not establish weights access. Same date; original methods. ^f5

## Views

- US/UK AISI warn that the report cannot establish whether the system is safe or appropriate for release and makes no claims about other o1 versions (§1.1–1.1.1). Confidence is explicitly preliminary. ^v1

## Summary

The institutes assessed biological, cyber and software/AI-development capabilities and sent preliminary results to OpenAI before launch. The public technical report permits inspection of their agent scaffolding, task selection, repeated attempts and comparison methods. It does not provide a release-specific timetable or a response-and-retest record.

The evaluated model is explicitly an early version. Its safeguards were incomplete relative to the planned public product, and it had tool-use and output-format problems. The institutes improved their own harness to avoid confusing those failures with underlying capability limits. Those improvements concern how the evaluator elicited performance. They are not evidence that OpenAI changed the production model because of this evaluation.

This distinction also limits conclusions about protection effectiveness. The report is a partial capability assessment, not a validation of the final mitigation stack. No concrete developer fix attributable to these tests, independently checked final safeguard configuration, or release delay was established in the sections read.

## Key numbers

- Three capability domains (§1); public model release December 5, 2024 (§2.2).
- Access duration and start date: unspecified (§2.1).

## Methods and limits

API-based ReAct agents and domain-specific tools; comparisons are sensitive to scaffolding and budgets (§2.2–2.4). Procedural sections read carefully; full archive preserves the remaining results without claiming every result was analyzed here.
