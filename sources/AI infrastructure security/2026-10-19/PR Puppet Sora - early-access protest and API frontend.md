---
type: source
kind: webpage
title: "PR Puppet Sora: early-access protest and public frontend"
author: ["PR-Puppets"]
publisher: "Hugging Face Spaces"
link: "https://huggingface.co/spaces/PR-Puppets/PR-Puppet-Sora"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Confidential access and security at external AI evaluators"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# PR Puppet Sora: early-access protest and public frontend

**Provenance.** Read the original Space's app.py and README through the publisher's raw-file endpoints. App cache: 35d56d312e66cb3a.bin; README: bcd34b98ec4e0e5e.bin. Contemporary reporting dates the exposure to November 26, 2024; the current source files do not date each claim, so issued is omitted. The README's MIT label is not treated as permission from OpenAI to redistribute model weights or outputs.

**Who is behind it.** A protest collective claiming early Sora access. Some signatories are named, others anonymous; membership in the alpha programme is disputed by reporting. Its statements about programme conditions are interested participant claims, not inspected contracts.

## Facts

- The collective says it received access as "early testers, red teamers and creative partners" (app.py, manifesto). As of the current artifact describing November 2024; original participant claim. This does not establish that every signatory was an authorised evaluator. ^f1
- It claims "every output needs to be approved by the OpenAI team before sharing" (manifesto). Same historical scope; participant account of a disclosure condition, not the agreement itself. ^f2
- The app implements hosted generation and polling against OpenAI's Sora backend, with authentication read from its environment; generation/download functions and the "Generate with Sora" tab are visible (app.py). As retrieved October 19, 2026; original code. No secret values were inspected or retained, and this app contains no model-weight distribution. The code does not prove a live endpoint still works. ^f3
- Its updated banner says "After 3 hours, OpenAI shut down Sora's early access temporarily for all artists" (app.py). Participant claim about November 26, 2024; no underlying revocation log or independent timing measurement supplied. ^f4

## Views

- PR-Puppets objects to unpaid testing and what it calls promotional exploitation of artists (manifesto). This explains its stated motive for publicising access, not evidence of a weight compromise. ^v1

## Summary

The original protest artifact is useful evidence of the route through which an early-access partner made unreleased functionality public. It contains a web frontend, generation and status requests to the developer's hosted service, and a mechanism for showing generated videos. That is a route to inference and outputs; it does not establish that OpenAI's weights left its infrastructure.

The authors describe themselves as testers, red teamers and creative partners and say public sharing of outputs required approval. Their updated banner reports suspension after three hours. These assertions concern programme membership, a confidentiality condition and the response timeline, and have different evidentiary status from what can be read directly in the code. The current file is also an edited artifact rather than an immutable snapshot of the initial exposure.

The companion Ars account records public generation and quotes OpenAI's spokesperson, while noting that the status of some signatories was disputed. The two sources describe the same exposure and should not be counted as separate leaks. Nothing read establishes a stolen weight file, an actual credential value, the number of unauthorised generations, or the terms of the executed artist agreements.

## Key numbers

- Three hours to suspension is the collective's claim, not a measured alert-to-revocation interval (f4).

## Methods and limits

Static code and manifesto review only; no endpoint execution. Contemporary timing and disputed membership are checked against [[Sora early-access exposure - Ars Technica November 2024]].
