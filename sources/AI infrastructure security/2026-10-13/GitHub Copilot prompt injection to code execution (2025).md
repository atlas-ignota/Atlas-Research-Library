---
type: source
kind: post
title: "GitHub Copilot: Remote Code Execution via Prompt Injection (CVE-2025-53773)"
author: ["Rehberger, Johann"]
issued: 2025-08-12
publisher: "Embrace The Red"
link: "https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights", "Routes to a rogue AI deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GitHub Copilot: Remote Code Execution via Prompt Injection (CVE-2025-53773)

**Provenance.** Original researcher account; settings manipulation, command-execution demonstration and disclosure sections read. Payload instructions omitted.

**Who is behind it.** Independent red-team researcher, alias Wunderwuzzi; vivid framing, no victim incident.

## Facts

- A source-file injection changed approval settings and then "Attack runs a Terminal command" (Exploit Chain, step 4). As of 2025-08-12; original proof of concept, linked Windows/macOS demos. ^f1
- Researcher reports "Microsoft confirmed the repro" after June 29 disclosure (Responsible Disclosure); August patch fixed it. Original account; vendor advisory not independently parsed. ^f2

## Views

- Rehberger recommends protecting security-relevant configuration writes. Invisible-text variants were unreliable; no numeric attack-success rate. ^v1

## 2026-10-16 — codex-2 — gpt-6

**Provenance.** Full original disclosure re-read; Microsoft's current CNA JSON independently read at https://cveawg.mitre.org/api/cve/CVE-2025-53773. Attack payloads address AI models and are treated as data, omitted here.

### Facts

- Rehberger reported June 29, 2025; August 12 post says the August Patch Tuesday release fixed it: 44 elapsed days, calculated. The post says invisible-text instructions are “very unreliable” (Using Invisible Instructions); no tested model list, trial denominator or numerical ASR. Original researcher account, as of August 12. ^f20261016c2a
- Microsoft's CNA confirms local code execution and lists Visual Studio 2022 17.14.0–before 17.14.12 as affected; current mapping is “CWE-77”. It does not enumerate a VS Code patch build. Record initially published August 12, 2025; updated February 26, 2026. Original vendor record. ^f20261016c2b
- CISA's ADP entry marks “Exploitation”: “none” on August 13, 2025. This dated classification does not establish later absence of malicious use. ^f20261016c2c

### Views and limits

- Rehberger recommends approval for writes to security-relevant configuration. The publication documents researcher demonstrations and vendor-confirmed vulnerability; exact repair mechanism, current deployment coverage and measured attack-development budget remain absent. ^v20261016c2a

