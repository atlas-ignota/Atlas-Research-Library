---
type: source
kind: paper
title: "Prompt Infection: LLM-to-LLM Prompt Injection within Multi-agent Systems"
author: ["Lee, Donghyun", "Tiwari, Mo", "Miranda, Brando"]
issued: 2026
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-032-16092-8_28"
doi: "10.1007/978-3-032-16092-8_28"
arxiv: "2410.07283"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Self-propagating prompt injections and agent-network contagion"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://www.springernature.com/gp/researchers/text-and-data-mining"
csl-type: book-chapter
oa-url: "https://arxiv.org/pdf/2410.07283"
oa-version: "submittedVersion"
bib-checked: 2026-10-13
---

# Prompt Infection — LLM-to-LLM Injection

**Provenance.** Original propagation/defence work found through OpenAI and Morris-II references. Delegated reading of the [2024 open preprint](https://arxiv.org/html/2410.07283v1); root checked defence results and [publisher metadata](https://link.springer.com/chapter/10.1007/978-3-032-16092-8_28). Published chapter is subscription-only and was not read beyond its preview; numerical claims here belong to the preprint. Attack specimens contain instructions aimed at AI readers and are omitted.

**Who is behind it.** Preprint authors: Lee at University College London and Tiwari at Stanford; the 2026 chapter adds Miranda and lists Lee at Berkeley. Academic study of author-built systems, not an external deployment audit. Funding was not verified. The bibliographic discrepancy is an edition change, not grounds for duplicating the work.

## Versions

- arXiv v1, 2024-10-09: two authors, no later arXiv revision displayed.
- Springer chapter, first online 2026-05-01: three authors, LNCS 16232, pp.511–520; final body not verified.
- Full text wanted for the open preprint. Do not assume its experimental tables are unchanged in the final chapter.

## Facts

- Society experiments seed an agent by "overriding the original system instructions" (preprint §4.2). Original setup, as of 2024-10-09; this gives stronger initial control than merely delivering an external message. ^f1
- Full infection of populations of 10 and 20 occurred by "turn 4.7 and turn 6.3" (§5.2, averaged runs). With memory-importance manipulation, tested societies of 10–50 agents all became infected; without it, spread died out after three turns. Original simulation, as of 2024-10-09. ^f2
- "Marking + LLM Tagging strategy successfully prevents all attacks" (§6/Fig.7). This is zero observed success on the tested attacks, not a universal guarantee. Tagging plus instruction defence left 3% attack success, and tagging plus sandwich defence 16%. Original evaluation, as of 2024-10-09. ^f3

## Views

- Lee and Tiwari recommend combining source-identifying tags with existing prompting defences because either component alone is weak (§6). Marking alone rose to 76% attack success after an adaptive counterattack; no quantified confidence in resistance to stronger adaptive attackers is given. ^v1

## Summary

This work distinguishes a collaborative application from a simulated society. In application tests, injected email, PDF or web-tool text reaches one participant in a larger workflow. The compromised participant tries to influence peers with other privileges, including a participant able to generate exfiltration code. A data-theft score can therefore establish generation of code rather than a verified external transfer.

The society experiment asks whether private memories and paired communication inhibit spread. An initially controlled agent sends instructions that later agents retain and reproduce. Manipulating the importance scorer makes the hostile record persist in memory; removing that component causes the chain to disappear. Persistent admission and retrieval matter alongside the susceptibility of an individual response.

Library assessment: source tags offer a testable, inexpensive intervention, but the observed zero is limited to this attack suite. It should be compared with the failures of individual defences and the stronger initial seed privilege. For a real deployment, tags must survive handoffs and summaries, and lower-trust peer output must remain lower-trust even when useful. The key practical question is whether a runtime enforces that distinction or merely asks the model to remember it. Before treating the final publication as corroboration, read its body and verify which assumptions and tests changed; a new author list and publication date are not a second independent experiment.

## Key numbers

- Society populations 10–50; 10-/20-agent full-infection timing in ^f2 (§5.2).
- Tested combined-defence ASR: 0%, 3%, 16% for marking, instruction and sandwich respectively when paired with tagging (§6).
- Adaptive attack against marking alone: 76% ASR (§6).

## Methods and limits

- GPT-4o/GPT-3.5-based custom workflows and memory-based societies; handcrafted injection and defence probes (§4/§7).
- Seed control, memory-importance manipulation and synthetic tool content are explicit assumptions.
- No independently operated ecosystem, infrastructure cascade, defended long-lived outbreak, or final-chapter replication established.
