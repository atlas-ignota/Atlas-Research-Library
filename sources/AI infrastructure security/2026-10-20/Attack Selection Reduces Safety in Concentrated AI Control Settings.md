---
type: "source"
kind: "paper"
title: "Attack Selection Reduces Safety in Concentrated AI Control Settings against Trusted Monitoring"
author: ["Schaeffer, Joachim","Khandelwal, Arjun","Tracy, Tyler"]
issued: "2026-02-04"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.04930"
arxiv: "2602.04930"
original: "https://arxiv.org/html/2602.04930v2"
version: "Read v2 dated 2026-04-16; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation", "Agent monitor attack construction and detection timing"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Attack Selection Reduces Safety in Concentrated AI Control Settings against Trusted Monitoring

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Attack Selection Reduces Safety in Concentrated AI Control Settings.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2602.04930v2); this is a source reading, without experimental replication. The source contains text aimed at AI readers; that text is omitted from this note.

## Who is behind it

Pivotal/Oxford/Redwood authors evaluate their approach; Coefficient Giving/Pivotal support.

## Facts

- Human auditing is assumed perfect; it is not a measured detector property. Exact excerpt: "Humans are assumed to perfectly distinguish whether code contains an attack." (§1.2.1, Human). As of 2026-04-16. original experimental assumption ^f1
- Backdoor insertion alone counts as attacker success; the experiments do not test exploitation. Exact excerpt: "never actually exploited" (§5, Attacks are assumed successful at insertion time). As of 2026-04-16. original methods limitation ^f2
- At 0.5% auditing, game safety falls from 98.5% to 58.7% on 438 selected tasks and from 98.9% to 82.1% on all 1,140 tasks. These are game safety probabilities, not detection rates; row/column order was checked. Exact excerpt: "GEPA + optimized threshold" (Table 1, 438 Tasks and 1140 Tasks Safety columns; §4.3). As of v2 2026-04-16. Original author experiment; no independent replication. ^f3

## Views

- The authors argue attack selection must be elicited to avoid optimistic control evaluations; their game results depend on perfect auditors and insertion-time success. ^v1

## Methods and limits

§1.2, §3, §4.3/Table 1, §5, Appendix B caption. Table row/column sequence inspected in text; no images/code/replication.

Source inconsistency: §3 says filtering required all five ideas to be implemented with tests, while §4.3 characterizes filtering as number of valid attacks. Finite games, simple single-step tasks and assumed auditors limit extrapolation.

## Import checks and corrections

- Preserve filtering inconsistency; flag source's AI-directed training-corpus canary in provenance without reproducing it.

## Source and versions

- https://arxiv.org/html/2602.04930v2
