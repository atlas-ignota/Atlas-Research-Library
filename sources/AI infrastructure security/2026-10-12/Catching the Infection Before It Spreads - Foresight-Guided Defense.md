---
type: source
kind: paper
title: "Catching the Infection Before It Spreads: Foresight-Guided Defense in Multi-Agent Systems"
author: ["Ma, Yue", "Yang, Ziyuan", "Zhang, Yi"]
issued: 2026-05-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.01758"
arxiv: "2605.01758"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Self-propagating prompt injections and agent-network contagion"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
bib-checked: 2026-10-13
csl-type: preprint
---

# Catching the Infection Before It Spreads — Foresight-Guided Defense

**Provenance.** Primary defence follow-up found through Agent Smith/Cowpox. Delegated reader read [v3](https://arxiv.org/html/2605.01758v3), revised 2026-05-14; root verified the archive history and main result table. Ignore leftover template conference/DOI fields in the manuscript. Infection examples contain instructions aimed at AI readers and are omitted.

**Who is behind it.** Ma, Yang and Zhang list Sichuan University/NTU affiliations. Authors evaluate their own proposed purification mechanism against published visual attacks and Cowpox; this is a preprint, not a deployed incident response. Funding was not verified.

## Facts

- FLP limits maximum cumulative infection "to 5.47% or lower" (§6.3/Table 1), with peak current infection 3.12%, in main 128-agent tests with four initial infection seeds over 64 rounds (§6.1). Untreated cumulative infection reaches 100% in Table 1. Original experiment, as of 2026-05-14. ^f1
- Several zero-infection rows result from "clearing all VirAEs before the first interaction round" (§6.3). Purification can therefore occur before seeded images cause the first measured infected response; zero is not evidence of recovering an already damaged fleet. Original experiment, as of 2026-05-14. ^f2
- The paper reports "2.0× time overhead" (§6.7.2). Additional simulated reasoning is a cost of the defence, not a free filter. Original benchmark, as of 2026-05-14. ^f3

## Views

- Ma and colleagues advocate localized diagnosis and removal rather than relying on a widely shared cure image (§4/§7). They argue that removal preserves greater retrieval and conversational diversity; generality beyond tested multimodal systems remains a research question, without quantified deployment confidence. ^v1

## Summary

Foresight-Guided Local Purification asks each agent to simulate its future responses under several personas. A carrier that drives similar harmful behavior across those otherwise different interactions provides a diagnostic signal. Recent exposure is handled by rolling the album back; older exposure triggers recursive partitioning to locate and remove the infectious image. The defence explicitly targets local carrier state.

Its main result reports cumulative infection as well as current infection. That makes it more informative for prevention than a low final harmful-output rate alone. The experiments also reveal how the order of intervention matters: some infectious images are deleted before any conversation can use them. Those trials demonstrate successful admission or early-detection control, not recovery after consequential actions.

Library assessment: the paper supplies one of the clearest measured stopping results in this literature, but for a narrow image-based environment. The additional model calls, access to the entire local album, and a repetitive behavioral signature are prerequisites worth testing. A capable worm that varies its messages, uses text or tools, or remains dormant may not give the same diagnostic signal. Practical trials should evaluate detection before dangerous actions, false removals of useful memories, normal task completion, and whether adversarial images return through a peer after deletion. Comparing the defence with [[Cowpox - Immunity of VLM-Based Multi-Agent Systems]] is valuable only when population, seeds, model and timing are held explicit.

## Key numbers

- Main tests: 128 LLaVA agents, four initial infection seeds, 64 rounds (§6.1).
- Maximum cumulative infection 5.47%; peak current 3.12% (Table 1/^f1).
- Reported runtime multiplier 2.0 (§6.7.2/^f3); not a production latency measurement.

## Methods and limits

- Multi-persona internal simulation, behavioral diversity tests, rollback and recursive image diagnosis.
- Selected additional multimodal backends broaden evaluation; text-only agents, general workflows and deployed peer messaging are little evaluated (§7.2).
- Prepared seed infections and pre-first-round cleaning differ from continuous attack admission or late incident response.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. At that fallback attempt no withdrawal notice was found and no formal retraction check completed; the record was then page-sourced with unknown retraction status. Later bibliography verification below supersedes that metadata status. Neither metadata pass reread the paper's scientific claims.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2605.01758 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
