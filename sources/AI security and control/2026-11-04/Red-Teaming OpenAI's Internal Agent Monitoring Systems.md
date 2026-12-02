---
type: "source"
kind: "post"
title: "Red-Teaming OpenAI's Internal Agent Monitoring Systems"
author: ["Rein, David","Kaufman, Adam","METR"]
issued: "2026-10-22"
publisher: "METR"
link: "https://metr.org/blog/2026-10-22-red-teaming-openai-agent-monitoring/"
accessed: "2026-11-04"
tier: 1
areas: ["AI security and control","AI infrastructure security"]
topics: ["Monitoring and intervention for internal AI agents"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Red-Teaming OpenAI's Internal Agent Monitoring Systems

**Provenance.** Imported from dot escher 2026-11-04/Red-Teaming OpenAI's Internal Agent Monitoring Systems.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://metr.org/blog/2026-10-22-red-teaming-openai-agent-monitoring/). The source contains text aimed at AI readers; that text is omitted here and from any retained full text.

**Who is behind it.** METR and Redwood Research performed the pilot with access supplied by OpenAI; OpenAI retained redaction rights. This is an external assessment with constrained disclosure, not an unrestricted audit.

## Facts

- The source states "eligible for monitoring" (findings;footnote6). 75–94% agentic internal Responses at leastGPT5.5;99.2% internalCodex subset. Intended monitoring distinct from actually reaching/completing pipeline. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "We have not evaluated these claims." (October29 remediation update in findings). OpenAI reports most patched,one fix ongoing and remaining gap not misuse-stack impact; assessors did not verify current status. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

METR recommends monitoring and control infrastructure that withstands deliberate attempts to evade oversight. Its October 29 update explicitly says it has not evaluated OpenAI’s subsequent monitoring-coverage claims. ^v1

## Summary

METR and Redwood conducted a three-week high-access pilot on OpenAI's historical internal monitoring system, producing a private report and a restricted public account. Their estimates distinguish intended eligibility from actual monitoring: eligible requests may still miss the pipeline because of errors or implementation gaps, and other research-inference volume was unquantified. They found several possible bypasses, with explicitly different confidence and validation levels. OpenAI later reported repairs, including one still ongoing, but the assessors did not evaluate those claims. The public report recommends monitoring accounting, regular checks and isolation between agents and monitors. Its access was substantial, while disclosure remained constrained by OpenAI redaction rights.

## Methods and limits

Complete public body/update/footnotes read;61page private report unread. Lab redaction rights; historical on/beforeJuly21 system, not expanded present coverage.

**Import corrections.** Source contains AI-directed training-canary instructions; omit and disclose in Provenance. full-text unavailable: plain "All rights reserved" and no reuse licence. Footer exact: © 2026 METR. All rights reserved.

## Reproduction

plain "All rights reserved" and no reuse licence. The page footer states: "© 2026 METR. All rights reserved." No full text made.
