---
type: source
kind: paper
title: "Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection"
author: ["Greshake, Kai", "Abdelnabi, Sahar", "Mishra, Shailesh", "Endres, Christoph", "Holz, Thorsten", "Fritz, Mario"]
issued: 2023-02-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2302.12173"
arxiv: "2302.12173"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Self-propagating prompt injections and agent-network contagion"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
---

# Not What You've Signed Up For — Indirect Prompt Injection

**Provenance.** Early primary research found by following the Morris-II/OpenAI references. Selected v2 experimental setup and malware/persistence demonstrations read at [arXiv HTML](https://arxiv.org/html/2302.12173v2); this is a targeted reading, not a review of every attack or final publication. Specimen prompts aimed at AI readers are omitted.

**Who is behind it.** Academic AI/security researchers developing the early indirect-injection taxonomy and proof-of-concept applications. Authors evaluate their own demonstrations; no independent replication or funding assessment in this reading.

## Facts

- The worm example uses a "synthetic application" (§4.2.3) able to read/compose/send email and consult an address book. Original demonstration, as of v2 in 2023: a poisoned email causes outgoing copies; no measured population or sustained hop count is supplied. ^f1
- Synthetic interfaces used "prepared content" and "cannot make any requests to real systems or websites" (§4.1.1). Original methods, as of v2 in 2023. Real Bing Chat tests elsewhere in the paper do not make the synthetic email-worm demonstration a deployed outbreak. ^f2
- The separate memory example resets the agent and re-poisons it when stored notes are read (§4.2.4/Fig.8), demonstrating within-agent persistence; exact anchor "The LLM agent is then reset". Original demonstration, as of v2 dated 2023-05-05. ^f3

## Views

- Greshake and colleagues regard automatic processing of incoming content as a possible route for prompts to behave as worms (§4.2.3). It is a mechanism claim supported by a mock example, with no quantified confidence or spread forecast. ^v1
