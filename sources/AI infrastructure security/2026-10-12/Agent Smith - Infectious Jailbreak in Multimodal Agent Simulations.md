---
type: source
kind: paper
title: "Agent Smith: A Single Image Can Jailbreak One Million Multimodal LLM Agents Exponentially Fast"
author: ["Gu, Xiangming", "Zheng, Xiaosen", "Pang, Tianyu", "Du, Chao", "Liu, Qian", "Wang, Ye", "Jiang, Jing", "Lin, Min"]
issued: 2024-02-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2402.08567"
arxiv: "2402.08567"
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
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
bib-checked: 2026-10-13
csl-type: preprint
---

# Agent Smith — Infectious Jailbreak in Multimodal Agent Simulations

**Provenance.** Primary ICML paper found through the worm literature. A delegated reader read v2 methods, results and appendices; root checked the PMLR bibliography and large-run seed/endpoint passages. [Open preprint](https://arxiv.org/html/2402.08567v2), first submitted 2024-02-13, revised 2024-06-03; [published PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/gu24e/gu24e.pdf). One work across these editions. Attack examples contain instructions aimed at AI readers and are omitted.

**Who is behind it.** Sea AI Lab, National University of Singapore and Singapore Management University; the paper identifies the project lead and student internships. Researchers construct and assess their own adversarial-image attack. No independent deployment validation or funding assessment in this reading.

## Facts

- The million-agent run had the image "inserted into the albums of 1024 agents" (§4.2/Appendix E.1). Population was 2²⁰ = 1,048,576; current infection reached 96.23% at round 22. Original simulation, as of 2024-06-03; smaller runs used a single seed, but this large run did not. Appendix D reports nearly a month on eight A100 GPUs for 32 rounds of the million-agent simulation. ^f1
- Large-run curves evaluate "one randomly sampled harmful question/answer" (Fig.19). Typical smaller tests use 256 agents, one seed and five harmful targets (§4.1/4.2). Infection is matching a chosen harmful output, not measured tool execution or physical damage. Original methods, as of 2024-06-03. ^f2
- Image corruption "may challenge but not stop the infectious jailbreak" (§4.4). Smaller albums slow propagation; no successful operational containment mechanism is demonstrated in this paper. Original ablations, as of 2024-06-03. ^f3

## Views

- Gu and colleagues propose the theoretical condition β ≤ 2γ, relating infection and recovery rates, for preventing sustained growth (§3.1). Designing a practical defence satisfying it remains open; this is a model-derived condition with no deployment confidence estimate. ^v1

## Summary

The attack is a persistent adversarial image rather than a language instruction copied word for word. Researchers optimize it to both trigger a target answer and be selected by the agent's CLIP-based image retrieval. The simulated conversation protocol sends a retrieved image from one agent to another and inserts the received image into the recipient's album. That environment supplies the copying operation; infection affects future retrieval and answers.

The result shows how a data item can keep exposing new decision contexts after the attacker stops intervening. It does not imply that a model runs a million independent processes or that a deployed network was compromised. Many logical agents share an underlying model and experiment. The headline's single-seed claim applies to smaller experiments and a theoretical extrapolation; the actual largest run uses a larger seeded set and one target behavior.

Library assessment: this is strong evidence for a particular contagion mechanism and a useful ancestor of the visual defence literature. To generalize it to infrastructure, specify what real workflow shares the carrier, how memories admit it, and what compromised outputs can authorize. A model's exact-response failure, an infected memory album, and unauthorized infrastructure control are different outcomes. The later [[Cowpox - Immunity of VLM-Based Multi-Agent Systems]] and [[Catching the Infection Before It Spreads - Foresight-Guided Defense]] tests should be read against this protocol rather than treated as universal prompt-worm defences.

## Key numbers

- Large run: 1,024 seeds; 96.23% current infection at round 22 (^f1).
- Typical smaller evaluation: 256 agents, one initial image, five chosen harmful behaviors (§4.1/4.2).
- Largest run: one harmful target; 32 rounds took nearly a month on 8 A100 GPUs (Appendix D/E). Conversation rounds are not elapsed network-spread time.

## Methods and limits

- White-box image optimization; mainly LLaVA-1.5 with fixed random-pair conversation/retrieval protocol. Selected InstructBLIP and heterogeneous-model tests broaden but do not remove the protocol assumptions.
- Memory mutation, image transmission and evaluation probes are researcher-defined. Harmful function calling uses a placeholder (§4.7).
- Image-carrier infection differs from textual self-reproduction and from copying weights or inference services.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. At that fallback attempt no withdrawal notice was found and no formal retraction check completed; the record was then page-sourced with unknown retraction status. Later bibliography verification below supersedes that metadata status. Neither metadata pass reread the paper's scientific claims.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2402.08567 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
