---
type: source
kind: webpage
title: "Secure use reference"
author: ["GitHub"]
publisher: "GitHub Docs"
link: "https://docs.github.com/en/actions/reference/security/secure-use"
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

# Secure use reference

**Provenance.** Current security reference, read at self-hosted runner hardening and JIT sections. No issue date displayed.

**Who is behind it.** Official platform guidance, not independently tested fleet guarantees.

## Facts

- JIT runners execute "at most one job" before removal (Using just-in-time runners). As of October 12, 2026; original registration semantics. ^f1
- "Re-using hardware to host JIT runners can risk exposing information from the environment." (same section). Original documented limitation, October 12, 2026. ^f2

## Views

- GitHub recommends clean environments, trust-separated runner groups and minimizing accessible secrets/metadata services (Hardening for self-hosted runners). ^v1

**Library inference.** Registration removal, fresh OS state, cache restoration and shared hardware are separate boundaries. The documentation's broad statement about hosted-VM persistence does not rule out external cache channels demonstrated in [[The Monsters in Your Build Cache - GitHub Actions Cache Poisoning]].
