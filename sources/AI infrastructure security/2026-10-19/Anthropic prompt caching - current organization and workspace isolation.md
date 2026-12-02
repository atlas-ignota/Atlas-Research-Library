---
type: source
kind: webpage
title: "Prompt caching"
author: ["Anthropic"]
publisher: "Claude API documentation"
link: "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"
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

# Anthropic prompt caching — current isolation boundaries

**Provenance.** Official live API guide, read to check provider claims about tenant cache boundaries. The page supplies no publication or mitigation-rollout date; none is inferred from search indexing.

**Who is behind it.** Anthropic documents its own serving guarantees, including partner platforms. This is a current provider assertion rather than an independent cross-tenant test or historical rollout record.

## Facts

- The guide states "Different organizations never share caches, even if they use identical prompts" (Cache storage and sharing). Original documentation, as accessed October 19, 2026. It does not give a deployment date. ^f1
- It further states "Caches are also isolated per workspace within an organization on the Claude API, Claude Platform on AWS, and Microsoft Foundry" while "Bedrock and Google Cloud use organization-level isolation only" (same section). Original current platform-specific boundary; organization isolation is not automatically isolation between every downstream application customer. ^f2

## Views

- Anthropic presents these boundaries as privacy controls. Whether an application's own pooling of credentials/workspaces preserves its end users' isolation requires application-level evidence; the guide supplies no quantitative side-channel retest. ^v1
