---
type: source
kind: webpage
title: "Control GitHub Actions cache access with cache-mode"
author: ["GitHub"]
issued: 2026-09-10
publisher: "GitHub Changelog"
link: "https://github.blog/changelog/2026-09-10-control-github-actions-cache-access-with-cache-mode/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Control GitHub Actions cache access with cache-mode

**Provenance.** Official rollout, followed from cache-poisoning research. Earlier [June 26 read-only defaults](https://github.blog/changelog/2026-06-26-read-only-actions-cache-for-untrusted-triggers/) are a separate supporting update.

**Who is behind it.** Platform vendor describing its own service; no independent post-rollout adversarial result found.

## Facts

- "The selected mode is enforced by the cache service" (feature description). As of September 10, 2026; original implementation claim. Modes: read, write, write-only, none. ^f1
- Called workflows "cannot receive more cache access than its caller granted" (same description). Original September 10, 2026 service boundary. ^f2
- Explicit declarations "override" low-trust read-only defaults (following paragraph); write permissions produce a warning. Original September 10, 2026 semantics. ^f3

## Views

- GitHub recommends least privilege to protect trusted workflows from poisoning; no stated success probability. ^v1
