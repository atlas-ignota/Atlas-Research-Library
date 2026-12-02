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
title: "Foundation Models adapter training"
author: ["Apple"]
publisher: "Apple Developer"
link: "https://developer.apple.com/apple-intelligence/foundation-models-adapter"
---

# Foundation Models adapter training

**Provenance.** Official Apple guide read directly, especially requirements and §4 Test generation. Found while checking claims of extracted Apple foundation-model weights. Undated page, accessed 2026-10-19.

**Who is behind it.** Vendor documentation specifying an authorized workflow and restrictions. It is evidence of Apple's stated distribution and intended use, not an independent confidentiality audit.

## Facts

- "This toolkit includes system model weights optimized for efficient adapter training." (§4 Test generation). The guide instructs loading base assets and running inference in a notebook or Python command-line example. Authorized toolkit access is distinct from extracting shipping device assets. As of access; original vendor documentation. ^f1
- Requirements include "Mac with Apple silicon and at least 32GB memory, or Linux GPU machines" (§2). The page does not establish an exact parameter count for these optimized assets. Capabilities here are adapter-specialized text generation. As of access; vendor specification. ^f2
- "You are only permitted to use these model assets for training adapters." (§4). Apple warns toolkit system-model behaviour may differ from the Foundation Models framework. These are usage/version boundaries, not a technical claim that other inference is impossible. As of access; original terms in guide. ^f3

## Views

- Apple presents adapter training as a way to specialize its on-device language model. The page documents authorized execution and modification through adapters; it supplies no extraction-resistance benchmark. ^v1
