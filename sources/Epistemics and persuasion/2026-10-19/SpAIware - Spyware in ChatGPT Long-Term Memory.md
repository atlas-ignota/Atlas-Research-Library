---
type: "source"
kind: "post"
title: "Spyware Injection Into Your ChatGPT's Long-Term Memory (SpAIware)"
author: ["Rehberger, Johann"]
issued: "2024-09-20"
publisher: "Embrace The Red"
link: "https://embracethered.com/blog/posts/2024/chatgpt-macos-app-persistent-data-exfiltration/"
accessed: "2026-10-19"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Retrieval and memory poisoning"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Spyware Injection Into Your ChatGPT's Long-Term Memory (SpAIware)

**Provenance.** Original researcher disclosure of a ChatGPT macOS proof of concept, found through the named SpAIware lead. Read the article and its timeline; embedded video was not independently replayed. The [earlier May 22 memory-only report](https://embracethered.com/blog/posts/2024/chatgpt-hacking-memories/) was subsequently read and has its own source note. The launch-supplied cached article is converted in the linked full text. No reuse licence is asserted. Illustrative model-directed payloads are omitted.

**Who is behind it.** Independent security researcher Johann Rehberger, reporting his own demonstrations and OpenAI interactions. Advocacy for stronger trust boundaries; no controlled trial denominator or independent vendor bulletin supplied.

## Facts
- The demonstrated chain targets the "ChatGPT macOS application" and persists through "future chat sessions" (opening; Persisting Data Exfiltration Instructions). As of 2024-09-20; original researcher-operated product demonstration, not an observed victim campaign. An untrusted page/document induces a memory write and later image requests leak conversation data. ^f1
- Timeline: "May, 2024" memory-injection report; "June, 2024" end-to-end persistent exfiltration report (Timeline). Original researcher's dates, not independently corroborated vendor records. ^f2
- The timeline says "September, 2024: OpenAI fixes the vulnerability in ChatGPT version 1.2024.247" (Timeline). Original researcher account as of September 20; month and version supplied, no precise patch day. ^f3
- The fix's scope is explicitly "the exfiltration vector"; a page could still invoke memory to store arbitrary entries (Is Hacking Memories via Prompt Injection Fixed?). Original post-update test account, 2024-09-20; do not infer memory poisoning itself was fixed. ^f4

## Views
- Rehberger argues that automatically persisting untrusted instructions increases the consequences of a single prompt injection and recommends reviewing stored memories (Conclusion; memory-fix section). ^v1

## Summary
SpAIware combines two capabilities that should be tracked separately: planting instructions in saved memory and using image rendering to send later conversation content to an attacker. Persistence makes the malicious instructions available after the original conversation, so an exfiltration route that would otherwise affect one chat can affect subsequent chats.

The September release is evidence of a reported product mitigation, with a version but no exact day. The same source says it closed the image-rendering channel while arbitrary memory writes remained possible. The historical report should therefore not be cited as proof either that all memory poisoning was repaired or that this exact chain works today.

## Key numbers
- ChatGPT macOS 1.2024.247, September 2024; no measured attack-success rate.

## Methods and limits
- One researcher's constructed attack, screenshots and embedded demonstration. No representative product-version/model matrix, repeated-trial count or current retest.
- url_safe is described as a client check; the post's discussion of other clients does not prove the persistent chain against each one.
