---
type: source
kind: webpage
title: "Prompt caching"
author: ["OpenAI"]
publisher: "OpenAI API documentation"
link: "https://developers.openai.com/api/docs/guides/prompt-caching"
accessed: 2026-10-19
tier: 3
areas: ["AI infrastructure security"]
topics: ["Prompt-cache isolation in shared LLM serving"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# OpenAI prompt caching — current organization and regional boundaries

**Provenance.** Official live API documentation, read to check the current cache-isolation claim. A historical companion, [Prompt Caching in the API](https://openai.com/index/api-prompt-caching/), bears October 1, 2024 and currently says organizations do not share caches; its historical revisions were not verified. The live guide has no issued date.

**Who is behind it.** The affected inference provider. This is documentation of stated product behavior, not independent evidence that a specific endpoint was retested or a dated patch was deployed.

## Facts

- The guide states "Caches are not shared across organizations and cannot be reused across regional processing boundaries" (Cache location). Original provider assertion as accessed October 19, 2026; publication and deployment dates are not supplied. ^f1
- The historical companion currently states "Prompt caches are not shared between organizations" (Monitoring Cache Usage). The page is dated October 1, 2024, but this session has not established whether that sentence appeared in its original edition. It describes chat prompt caching and should not override Gu and colleagues' separate historical embedding-API measurement. ^f2

## Views

- OpenAI presents organization and region as cache boundaries. An API relay that pools multiple customers under one organization needs its own isolation scheme; this page supplies no per-downstream-user guarantee. ^v1
