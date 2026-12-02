---
type: source
kind: webpage
title: "Background mode"
author: ["OpenAI"]
publisher: "OpenAI API documentation"
link: "https://developers.openai.com/api/docs/guides/background"
accessed: 2026-10-12
tier: 3
areas: ["AI security and control"]
topics: ["Agent cancellation and process cleanup"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Background mode

**Provenance.** Read background execution, cancellation, streaming and Limits. No publication date shown. The page includes an llms.txt documentation-index pointer; treated as page data. Used the OpenAI Docs skill's official documentation workflow.

**Who is behind it.** Provider's own API specification, not measured incident-response performance.

## Facts

- Authenticated clients can "cancel an in-flight response" with POST /v1/responses/{response_id}/cancel (Cancelling a background response). As of October 12, 2026; original documentation. ^f1
- "Cancelling twice is idempotent"; subsequent calls return the final response object (same section). Same date; original documentation. ^f2
- Synchronous-response cancellation instead says "terminate the connection" (Limits, item 2). Same date; original documentation. ^f3

## Views

No separate assessment.
