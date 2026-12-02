---
type: source
kind: paper
title: "Autonomous LLM Agent Worms: Cross-Platform Propagation, Automated Discovery and Temporal Re-Entry Defense"
author: ["Zha, Mingming", "Wang, Xiaofeng"]
issued: 2026-05-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.02812"
arxiv: "2605.02812"
accessed: 2026-10-12
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
tier: 2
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

# Autonomous LLM Agent Worms — Cross-Platform Propagation and Re-Entry Defense

**Provenance.** Preprint found through citation/search follow-up to Morris-II and AgentWorm. Read v1 threat model, evaluation, defence, theorem assumptions and disclosure limits at [the full HTML](https://arxiv.org/html/2605.02812v1).

**Who is behind it.** Zha lists Indiana University Bloomington and Wang Nanyang Technological University. Academic security research evaluates its own attack and mitigation. Funding was not stated in the read passages. Ongoing disclosure anonymizes frameworks and withholds versions, payloads and patches, substantially limiting independent checking.

## Facts

- Evaluation used "accounts and agents operated by the authors" (§4.1). Original experiment, as of 2026-05-04: three production frameworks in isolated testbeds, with no third-party deployments or real user data. Table 1 counts 31 carriers, five in system prompts and 26 in user prompts. ^f1
- Table 4 defines its hop count as "the number of agents infected in a single chain" (§4.5). It reports three infected agents for each framework and the mixed-framework chain; this is not three transmissions beyond an initial victim. Original experiment, as of 2026-05-04. ^f2
- RTW-A "blocked all demonstrated attack chains" (§4.9) on Framework A, through denied re-entry, sealed configuration, typed memory promotion and runtime capability attenuation. Original report, as of 2026-05-04; no defence trial denominator or latency/usability measurement is supplied. ^f3
- Table 5 reports "100%" single-hop and multi-hop compliance for GPT-4o-mini and Gemini-2.5-Flash (§4.7). Original report, as of 2026-05-04; trial counts are absent, so uncertainty cannot be quantified. ^f4

## Views

- Zha and Wang recommend external enforcement of the write → later context read → powerful action sequence. Their theorem depends on complete mediation, persistent trustworthy labels, clean initialization and declassification outside the LLM (§5.7); it is conditional assurance, with no numeric confidence stated. ^v1

## Summary

The proposed worm exploits long-lived state rather than a transient chat alone. Hostile content induces an agent to record a persistent instruction, a later scheduled turn loads that record, and the agent forwards related content to peers. The receiving agent can have different tools and greater privileges. The paper reports successful mixed-framework chains, making heterogeneity an explicit part of the test instead of assuming all peers share one assistant implementation.

Its defence addresses several places where the same chain can be broken. Ordinary files retain a taint label and cannot later re-enter a capable decision context. Static instruction files are sealed. Candidate memories enter a separate store and require typed promotion. When external content must be read, the runtime reduces the contaminated context's ability to send messages or create persistent instructions. The model cannot itself declare its input clean.

Library assessment: this is a useful architectural proposal and a bounded proof of concept. It supplies a stronger control concept than merely warning a model, but the disclosed evidence cannot support a deployment reliability estimate. Future verification should check whether labels survive copying, renaming, serialization, summaries and restarts; whether every messaging and instruction-loading route is mediated; and whether operators can complete ordinary work under the restrictions. The theorem's assumptions are precisely the implementation obligations to audit. The source's broad language about production frameworks should be read alongside its entirely researcher-operated testbed.

## Key numbers

- Three frameworks; 31 discovered carriers (5 system-prompt, 26 user-prompt), Table 1.
- Three infected agents per chain, including mixed-framework chain, Table 4/^f2.
- GPT-4o-mini and Gemini-2.5-Flash: reported 100% single/multi-hop compliance, Table 5; trial counts absent.

## Methods and limits

- Source-graph analysis ranks persistent carriers; an LLM optimization loop aims to preserve propagation intent through summarization (§3).
- Table 4 mentions elapsed time in its caption but contains no time column. Ecosystem compromise within minutes is an extrapolation, not a measured clock.
- Messaging disabled stops propagation while persistence remains; file writes disabled stop persistence while propagation remains (Table 6). Blocking one phase is not total elimination.
- Platform names, versions, detailed measurements, defence patches and overhead are deferred (§4/§8). No cross-operator outbreak or infrastructure-control test is shown.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. At that fallback attempt no withdrawal notice was found and no formal retraction check completed; the record was then page-sourced with unknown retraction status. Later bibliography verification below supersedes that metadata status. Neither metadata pass reread the paper's scientific claims.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2605.02812 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
