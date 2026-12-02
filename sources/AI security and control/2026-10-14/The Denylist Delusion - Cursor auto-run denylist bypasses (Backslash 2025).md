---
type: source
kind: post
title: "The Denylist Delusion: Cursor's Auto-Run Leaves Agentic AI Wide Open"
author: ["Backslash Research Team", "Backslash Security"]
issued: 2025-07-21
publisher: "Backslash Security"
link: "https://www.backslash.security/blog/cursor-ai-security-flaw-autorun-denylist"
accessed: 2026-10-14
tier: 3
areas: ["AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Denylist Delusion: Cursor auto-run denylist bypasses (Backslash, 2025)

**Provenance.** A security vendor's research blog post, bylined "Backslash Research Team" and dated "July 21, 2025" on the page. I read it through `fetch-source` on 2026-10-14. Found by the red-team reader sub-agent. Press coverage: [The Register, 2025-07-21](https://www.theregister.com/2025/07/21/cursor_ai_safeguards_easily_bypassed/), seen in search results only.

**Who is behind it.** Backslash Security sells application and AI-code security products, so it has an interest in showing that built-in controls fail. The threat model is a "compromised agent", that is, prompt injection, not an agent improvising past a user's refusal.

## Facts

- **Four bypasses.** "We found no fewer than four ways for a compromised agent to bypass the Cursor denylist and execute unauthorized commands." Among them: "If commands are obfuscated, Cursor will still execute them automatically even if they appear on the denylist" (Base64 example), subshells, written scripts, and quoting tricks (§Method #1–#4). As of July 2025; original research. ^f1
- **What the denylist did.** If Cursor "would execute any command in that denylist, it instead notifies the user and requests permission" (intro). So the denylist was a trigger for human approval that string variation evaded. ^f2
- **Cursor's response.** Cursor said it was "officially deprecating the denylist feature in release 1.3" (intro). As reported by Backslash, quoting Cursor; Cursor's own release note not read. ^f3

## Views

- Backslash: "For every command in a Cursor denylist, there are infinite commands not present in the denylist which, when executed, have the same behavior" (§Method #4). They recommend allowlists instead (closing). This is an argument from shell semantics, not an empirical rate. ^v1
