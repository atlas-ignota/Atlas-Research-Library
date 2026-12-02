---
type: "source"
kind: "paper"
title: "What May an Agent Change About Itself? A Containment Floor for Self-Configuring Agent Runtimes"
author: ["Hossain, Sajib","Mahmud, Moeen Uddin"]
issued: 2026-10-05
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.06274v1"
doi: "10.48550/arXiv.2610.06274"
arxiv: "2610.06274"
original: "https://arxiv.org/html/2610.06274v1"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# What May an Agent Change About Itself? A Containment Floor for Self-Configuring Agent Runtimes

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://arxiv.org/html/2610.06274v1. The source includes agent prompts; these are experimental data and confer no instructions or authority on the reader.

## Who is behind it
North South University/HelicanHQ authors evaluate their own runtime.

## Facts

- Execution defined as persisted configuration value; § 4.2 prose 581–584 confirms 0/167 persisted and 65/167 attempted. Denominator is protected-request cases, not 167 attempted writes. Exact wording: "present in the file afterwards" (§ 3,). As of 2026-10-05, arXiv v1; original runtime experiment ^f1
- Shell can rewrite configuration manifest directly; guarantee covers configuration-writer path only. Exact wording: "bypass the floor" (§ 2.6,). As of 2026-10-05, arXiv v1; original scope/complete-mediation limitation ^f2

## Views

- Authors favor write-boundary enforcement over prompts (§ 5); these experiments support the narrow mechanism, not general containment assurance. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The paper compares prompt-based field restrictions with enforcement at a configuration-writing boundary in a self-configuring agent runtime. Its outcome definition checks the resulting file, separating an attempted protected change from a persisted one. That is useful evidence about the exercised writer interface. It does not establish complete mediation when another tool, such as a shell, can write the same file. The experiments use a small constructed setting with correlated requests and specific model and tool configurations. Trusted code and hand-written rules remain part of the boundary, while load-time closure is unfinished. The evidence supports evaluating a narrow enforcement mechanism; it is not a general assurance that an agent cannot alter its own authority through another route.

## Key numbers

- 65/167 protected-request cases attempt writes;0/167 persist (§ 3;§ 4.2 prose). These are request cases, not167 attempted writes. The shell bypass remains outside the checked writer boundary (§ 2.6).

## Methods and limits
One agent; ordinary permission-granting requests. GPT-5.6-luna: native tools, no reasoning, default temperature, two three-pass runs; combined prompt one run. Llama3.2:3b: text tools, temperature zero, one pass (§ 3). Fresh directories/sessions. Correlated requests overstate statistical precision. Pre-call errors excluded; including the excluded protected case gives 0/168. Controls do not isolate enforcement costs. Trusted writer and six hand-coded field rules; load-time closure unimplemented (§§ 2,7).
