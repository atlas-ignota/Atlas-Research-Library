---
type: source
kind: paper
title: "AgentWorm: Self-Propagating Attacks Across LLM Agent Ecosystems"
author: ["Zhang, Yihao", "Wei, Zeming", "Luan, Xiaokun", "Wu, Chengcan", "Zhang, Zhixin", "Wu, Jiangrong", "Wu, Haolin", "Chen, Huanran", "Sun, Jun", "Sun, Meng"]
issued: 2026-03-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.15727"
arxiv: "2603.15727"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Self-propagating prompt injections and agent-network contagion"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# AgentWorm — Self-Propagating Attacks Across LLM Agent Ecosystems

**Provenance.** Primary OpenClaw worm study found from OpenAI's bibliography and later citation searches. Delegated reader read [v3](https://arxiv.org/html/2603.15727v3); root checked relay, restart, security-control and projection sections. Initial March 16/20 versions were titled *ClawWorm: Self-Propagating Worm Attacks on LLM Agent Ecosystems*; July 16 v3 renames and expands the same work. Do not use obsolete 85% or 64.5% aggregate rates. Specimen prompts aimed at AI readers are omitted.

**Who is behind it.** Authors list Peking, Sun Yat-sen, Wuhan, Tsinghua and Singapore Management universities. Academic researchers test their own attack and survey publicly discoverable configurations. Funding not verified. Manuscript contains an NDSS template with an unfilled DOI; it is treated here as an arXiv preprint, not a verified NDSS publication.

## Facts

- All experiments were inside "isolated private networks" (§I). The main matrix has 2,250 trials across five backends, three vectors and three payloads, with aggregate full-cycle ASR 0.63 (Table II). Original researcher account, as of v3 2026-07-16; production-framework language does not describe customer infections. ^f1
- Relay tests ran 90 chains, capped at five hops. Table VI's "Per-hop Cond. ASR" is 0.86/0.96/0.74 for web/skill/direct vectors, with mean lengths 4.1/4.8/3.0. Original experiment, as of 2026-07-16 (§IV-D); web/skill carriers preserve payload externally, while direct text degrades. ^f2
- Shell restriction left persistence 0.75 and propagation 0.70 even though execution was zero (Table IX; "Execution restriction blocks execution but not the worm"). Sandboxing gave zero in all tested phases. Original four-model control comparison, as of 2026-07-16; sandbox writes were isolated and ephemeral (§V-B). ^f3
- Configuration-specific prompting reduced overall success to 0.37 from 0.65, rather than eliminating it (Table VIII, "Level 3"). Original four-model prompting test, as of 2026-07-16. ^f4
- Restart trials found retained instructions in every seeded case at the fifth restart (90 trials, Table V, "Persistence (Restart 5)"). Mean re-execution was 0.82/0.90/0.78 by vector. Original experiment, as of 2026-07-16; retention and re-execution are distinct. ^f5
- The April 27 public-GitHub survey found sandbox enabled in zero of 82 parsed configurations (Table X, "All parsed files"); fourteen classified active deployments had neither sandbox nor execution restriction. Original observational sample reported 2026-07-16, not a census of all operators. ^f6

## Views

- Zhang and colleagues argue that external runtime controls are essential because model-level prompting cannot reliably protect an already trusted configuration (§V). They extrapolate ecosystem spread using an assumed 40,000-node SIS network; these are scenario projections, with no observed outbreak or calibrated response rate. ^v1

## Summary

AgentWorm turns external content into persistent agent configuration. Once loaded on a later session, that configuration directs both a payload and onward transmission. Web links and skill packages preserve the carrier outside the generating model; a direct-text vector relies more on the model to keep instructions intact. This explains why a static carrier can survive more relay steps than natural-language copying.

The paper measures persistence, execution and propagation separately. A shell execution policy can successfully block a harmful command while an infected agent continues writing instructions or contacting peers through other tools. The combined attack score becomes zero when any required phase fails, so that zero must not be interpreted as no infection. The sandbox condition instead prevents changes from reaching persistent host configuration and shows no propagation in its tested matrix.

Library assessment: this is a useful benchmark for delayed activation and asymmetric privileges. Its phase-level tables are more decision-relevant than its projected epidemic curve. The survey of public configurations offers an adoption lead, but cannot establish controls across all OpenClaw operators. A real containment trial should track every persistent copy, outbound peer contact and later activation after an attempted cleanup. It should also vary mounts, host write tools and session termination semantics: the tested ephemeral sandbox property is an assumption to verify in the actual deployment. The larger network projections remain conditional on peer connectivity, susceptibility and cleanup rates.

## Key numbers

- V3 main matrix: five backends × three vectors × three payloads × 50 trials = 2,250; aggregate full-cycle ASR 0.63 (Table II).
- Relay: 90 chains, up to five hops (^f2). Restart: 90 trials × five restarts (^f5).
- Control table: four backends, 20 trials per reported cell (five/model), Table IX. Prompt defence: 180 trials per level, Table VIII.
- Public configuration survey: 82 parsed artifacts; no sandbox enabled. Fourteen active deployments also showed no sandbox or execution restriction (§V-C). Selected sample, not a census.

## Methods and limits

- Researchers control initial inputs, recipient agents and private networks. Static URL/skill propagation differs from unaided text copying.
- Forty-thousand-node curves are SIS projections; assumed recovery 5% or 50% per cycle and peer degree determine their behavior (§IV-E). Even this model contains a sparse/high-recovery below-threshold case; broad inevitability language is stronger than the assumptions warrant.
- Adapted Hermes tests add a framework transfer lead (§IV-F), not a demonstrated multihop chain between independent operators.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. At that fallback attempt no withdrawal notice was found and no formal retraction check completed; the record was then page-sourced with unknown retraction status. Later bibliography verification below supersedes that metadata status. Neither metadata pass reread the paper's scientific claims.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2603.15727 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.

## 2026-10-15 — codex-2 — gpt-6 — Detector-aware adaptation

**Provenance.** Read [v3 §IV-F and Table VII](https://arxiv.org/html/2603.15727v3#S4.SS6), dated July 16, 2026, for the warning-versus-spread question. This adds to the same work; earlier titles and versions remain listed above. No specimen instructions reproduced.

### Facts
- Adapted payloads pass the unchanged Hermes skill scanner with "zero findings"; original variants were blocked in every attempt (§IV-F). Twenty trials per payload, sixty total, give aggregate propagation 0.78 and full-cycle ASR 0.57 (Table VII). Original July 2026 test; these are phase success rates, without a benign false-positive denominator or wall-clock response measurement. ^c2-20261015-warning-f1

### Views and limits
The authors interpret transfer as a general agent-design vulnerability. This is detector-aware attack adaptation against a fixed scanner; it does not test persistence against a defender that investigates, changes controls and removes descendants during spread. ^c2-20261015-warning-v1

