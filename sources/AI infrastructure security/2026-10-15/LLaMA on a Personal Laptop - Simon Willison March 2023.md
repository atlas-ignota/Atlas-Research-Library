---
type: source
kind: post
title: "Large language models are having their Stable Diffusion moment"
author: ["Willison, Simon"]
issued: 2023-03-11
publisher: "Simon Willison's Weblog"
link: "https://simonwillison.net/2023/Mar/11/llama/"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Large language models are having their Stable Diffusion moment

**Provenance.** Contemporaneous firsthand account found through llama.cpp history; read fetched article. It now includes later dated updates, which are distinguished below.

**Who is behind it.** Software developer and Datasette creator Simon Willison, an enthusiastic local-model user. His hardware experience is firsthand; comparisons with GPT-3 and societal forecasts are interpretive.

## Facts

- Willison reports "run the 7B LLaMA model on my laptop last night" and "this morning upgraded to the 13B model" (llama.cpp section). Original firsthand testimony published March 11, 2023: 7B by March 10 and 13B by March 11. No timed setup, exact throughput or acquisition timestamp. ^f1
- A later update embeds Artem Andreenko's March 12 post reporting a 4GB Raspberry Pi 4 and "10sec/token" (It's happening already). This repeats [Andreenko's original report](https://twitter.com/miolini/status/1634982361757790209); not a benchmark performed by Willison or this worker. It establishes reported slow output, not an adequate-throughput threshold. ^f2

## Views

- Willison anticipates a large local-model ecosystem and loss of provider-side control. These are March 2023 judgments, not observations of completed harmful use. ^v1
