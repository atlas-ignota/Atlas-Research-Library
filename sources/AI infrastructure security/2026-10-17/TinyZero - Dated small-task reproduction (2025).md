---
type: "source"
kind: "webpage"
accessed: "2026-10-17"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Post-training scaling and capability elicitation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "TinyZero"
author: ["Pan, Jiayi","Zhang, Junjie","Wang, Xingyao","Yuan, Lifan","Peng, Hao","Suhr, Alane"]
issued: "2025-01-24"
publisher: "GitHub"
link: "https://github.com/Jiayi-Pan/TinyZero"
---

# TinyZero

**Provenance.** [January 24 README snapshot](https://github.com/Jiayi-Pan/TinyZero/tree/eea5c1cd63508b93ef9d84227512044dd3732eb0) read, with [commit](https://github.com/Jiayi-Pan/TinyZero/commit/eea5c1cd63508b93ef9d84227512044dd3732eb0) timestamp independently checked through GitHub API. Current repository is a later version of the same work.

**Who is behind it.** Academic researchers demonstrating an inexpensive RL experiment with existing Qwen/veRL infrastructure. Author claims, not an independent cost or capability audit.

## Facts

- The dated snapshot claims a "3B base LM" develops verification/search behavior and advertises an experiment "for < $30" (README opening). Training instructions are for Countdown. As of January 24, 2025; original demonstration claim. ^f1
- Commit eea5c1cd63508b93ef9d84227512044dd3732eb0 is dated January 24, 2025, four calendar days after DeepSeek's [January 20 announcement](https://api-docs.deepseek.com/news/news250120/). This dates a public small-task reproduction claim, not a four-day recreation of frontier R1. Original commit/release records; calculated. ^f2

## Views

- The authors present a small experiment as reproducing a reasoning phenomenon. The <$30 claim excludes creating the pretrained base model and does not establish a complete R1 training cost. ^v1
