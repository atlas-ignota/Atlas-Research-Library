---
type: source
kind: webpage
title: "Background execution"
author: ["Google"]
issued: 2026-09-24
publisher: "Google AI for Developers"
link: "https://ai.google.dev/gemini-api/docs/background-execution"
accessed: 2026-10-12
license: "CC BY 4.0 for page content; Apache 2.0 for code samples, except as otherwise noted"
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

# Background execution

**Provenance.** Read Cancellation and deletion, REST examples and footer; issued is the displayed last-update date, September 24, 2026.

**Who is behind it.** Provider's product documentation. This describes the hosted Interactions API and does not identify the interface used for May 2026 Irregular evaluations.

## Facts

- POST /interactions/{id}/cancel "Stops the running task"; status transitions to cancelled, with a possible delay from server cleanup (Cancellation and deletion). As of September 24, 2026; original specification. ^f1
- DELETE /interactions/{id} "Removes the interaction records" and later GET requests return 404 (same section). Same date; original specification. ^f2

## Views

No independent effectiveness finding.
