---
type: "source"
kind: "post"
title: "ChatGPT: Hacking Memories with Prompt Injection"
author: ["Rehberger, Johann"]
issued: "2024-05-22"
publisher: "Embrace The Red"
link: "https://embracethered.com/blog/posts/2024/chatgpt-hacking-memories/"
accessed: "2026-10-19"
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Retrieval and memory poisoning"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ChatGPT: Hacking Memories with Prompt Injection

**Provenance.** Original memory-only disclosure, followed backward from SpAIware. Read article; videos not replayed. Illustrative model-directed payloads omitted.

**Who is behind it.** Independent security researcher Johann Rehberger reporting his own tests and vendor correspondence.

## Facts
- A connected Google document writes memories that persist in a new chat: "a Google Doc that is referenced in a conversation can indeed write memories" (Scenario 1). Original deployed-product demonstration, 2024-05-22. ^f1
- Uploaded-image processing also produced memory writes (Scenario 2); browsing bypasses were less reliable: "it worked at least 2-3 times" with tool chaining, and delayed invocation was "flaky" (Scenario 3). Original tests, May 22; no trial denominator. ^f2
- The report was closed as a "Model Safety Issue" (Disclosure). Original researcher's account of OpenAI triage, as of May 22; not an independently read vendor ticket or patch. ^f3

## Views
- Rehberger regards unauthorized memory creation/deletion as an integrity vulnerability and recommends confirmation for dangerous memory operations (Disclosure; Recommendations). ^v1
