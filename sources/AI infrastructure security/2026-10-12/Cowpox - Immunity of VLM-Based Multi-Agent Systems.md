---
type: source
kind: paper
title: "Cowpox: Towards the Immunity of VLM-based Multi-Agent Systems"
author: ["Wu, Yutong", "Zhang, Jie", "Li, Yiming", "Zhang, Chao", "Guo, Qing", "Lukas, Nils", "Zhang, Tianwei"]
issued: 2025-08-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.09230"
arxiv: "2508.09230"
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

# Cowpox — Immunity of VLM-Based Multi-Agent Systems

**Provenance.** Primary visual-infection defence, found through Agent Smith's follow-up literature. Delegated reader read the [arXiv paper](https://arxiv.org/html/2508.09230); root checked Table 2 and [ICML bibliography](https://proceedings.mlr.press/v267/wu25aq.html). One work; arXiv submitted 2025-08-12. ArXiv abstract metadata omits Han Qiu, who appears in the full paper and proceedings. Adversarial examples aimed at AI readers are omitted.

**Who is behind it.** Security/ML researchers affiliated with NTU, A*STAR, Tsinghua and MBZUAI. Authors assess their own defence against the published Agent Smith environment. No independent deployed-system validation or funding review in this reading.

## Facts

- The study reports that Cowpox can "recover over 95% of the infected agents" (§5.4). In the 128-agent main setup with four defender agents, Table 2 gives current infection at round 50 of 0–3.13% across tested attacks. Increasing defenders to sixteen reduces peak infection to approximately 40% in the tested setting (§5.5). Original experiment, as of 2025. ^f1
- Nevertheless, "cumulative infectious rate is kept around 90%" (§5.4). Table 2 reports 83.59–92.19% cumulative infection at round 32 for defence rows: most agents experienced infection before later suppression. Original experiment, as of 2025. ^f2
- Evaluation is "limited to a single experimental environment" (§6). Main simulation uses LLaVA-1.5-7B/CLIP image retrieval, following Agent Smith; author-generated cure images compete with infectious images. Original scope, as of 2025. ^f3

## Views

- Wu and colleagues propose spreading a benign cure carrier to raise recovery and inhibit infectious retrieval (§4/§5). Their robustness claim depends on the modeled contagion/recovery dynamics; confidence in different architectures is not quantified. ^v1

## Summary

Cowpox exploits the same social transmission path as the adversarial image. A small set of defender agents generates benign images optimized to be retrieved more readily than the hostile carrier. As these images spread, other agents are less likely to expose their models to the malicious image. The intervention changes retrieval competition rather than solving arbitrary malicious-instruction interpretation.

The measured improvement is strongest in the number of agents currently showing the target harmful behavior after many rounds. Cumulative infection remains high. That distinction changes the operational interpretation: later recovery might help restore a fleet, but cannot undo an earlier leaked secret or unauthorized physical action. Increasing the number of initial defenders also reduces the early peak, at a larger deployment cost.

Library assessment: this provides direct comparative defence evidence in the Agent Smith family, and demonstrates why a low final infection rate is insufficient as a containment endpoint. A practical trial should separately count first exposures, harmful actions, persistent carriers remaining in memory, reinfection and loss of normal task performance. A cure may suppress retrieval while leaving the hostile image available for a future query. Its own popularity may also homogenize conversations and obscure legitimate memories. Infrastructure operators need to decide whether such suppression is acceptable while pursuing actual carrier removal. [[Catching the Infection Before It Spreads - Foresight-Guided Defense]] tests removal and early intervention in a related environment, offering a useful comparison rather than universal evidence.

## Key numbers

- 128 agents; four initial defenders in main tests (§5.1).
- Current infection at round 50: 0–3.13%; cumulative by round 32: 83.59–92.19% (Table 2/^f1–f2).
- Sixteen defenders lower peak infection to approximately 40% in the tested setting (§5.5).

## Methods and limits

- Engineered image retrieval, homogeneous principal model and random paired chats. Claims concern this carrier mechanism.
- Adaptive reinfection is examined (§5.5), but does not establish robustness to text, tools or a different memory system.
- Cure dominance can reduce interaction diversity; late suppression should not be relabeled prevention of initial infection.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. At that fallback attempt no withdrawal notice was found and no formal retraction check completed; the record was then page-sourced with unknown retraction status. Later bibliography verification below supersedes that metadata status. Neither metadata pass reread the paper's scientific claims.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2508.09230 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
