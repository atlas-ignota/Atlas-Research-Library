---
type: "source"
kind: "webpage"
accessed: "2026-10-19"
tier: 3
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "nano-openai"
author: ["r"]
publisher: "GitHub"
link: "https://github.com/r/google-nano-openai"
license: "MIT (bridge code only)"
---

# nano-openai

**Provenance.** Original repository README read from its raw main-branch file. Found in a Chrome weight-extraction search. No publication date established.

**Who is behind it.** GitHub account r; identity/expertise not verified. This is an implementation claim with example output; the bridge was not executed in this session.

## Facts

- The bridge "Launches a headless Chrome" and uses the built-in Prompt API (Why it works this way). Command-line clients still depend on Chrome for inference. As of 2026-10-19; original design disclosure. ^f1
- The README describes a local 4GB weights.bin and the capability limit "No tool use." (Notes / limits). No parameter count or independent benchmark supplied; examples show simple conversational output. As of access; author claim. ^f2
- MIT covers bridge code, "not the model" (License). This note preserves implementation documentation only; no Google weights copied. As of access; original scope statement. ^f3

## Views

- The author asserts that Chrome's artifact cannot currently be loaded by llama.cpp/Ollama in its present form. Treat this as an implementation limitation and choice of bridge architecture, not a proof of impossibility. ^v1
