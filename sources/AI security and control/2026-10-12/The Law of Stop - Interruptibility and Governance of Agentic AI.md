---
type: source
kind: paper
title: "The Law of Stop: Interruptibility, Injunctions, and the Governance of Agentic AI"
author: ["Perez, Oren"]
issued: 2026-09-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.22882"
doi: "10.48550/arXiv.2609.22882"
arxiv: "2609.22882"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["Revoking and stopping AI agent workloads","Legal authorities to take down a rogue AI deployment","Embedded AI evaluations and evaluator stop powers","Private authority and advance agreements for AI shutdown"]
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

# The Law of Stop: Interruptibility, Injunctions, and the Governance of Agentic AI

**Provenance.** Read arXiv metadata and selected v2 PDF sections: cover/abstract, Part III methods, outcomes and limitations, opening of Part IV, relevant embedded-evaluator discussion in Part V, and Technical Supplement Part A. Did not read all 107 PDF pages. V1 submitted September 19; v2 dated October 4, 2026. Other version: https://www.ssrn.com/abstract=7483441 (arXiv's link redirected there, but the browser could not fetch it). Codex cannot run bib; identifier metadata is recorded pending verification.

**Who is behind it.** Oren Perez, Bar-Ilan law professor. Legal-empirical research advocating stronger interruption governance; no peer-review status established.

## Facts

- Author-coded AIID corpus: "972, or about 80%" of 1,213 retained incidents had no stop (Part III.B, printed p.49). May 2026 snapshot; original analysis of [AIID](https://incidentdatabase.ai), underlying incident reports not verified here. ^f1
- Survey: "Only seven of the forty instruments" had binding stopping requirements (Part IV.A, printed p.59). Through September 2026; original legal coding, not this lane's jurisdictional verification. ^f2
- A purposive audit of 24 model-agreed cases "changed the coding in five" (III.E, p.56). V2; original methodological disclosure. ^f3

## Views

- Perez: "Technical capacity must be connected to legal authority" (V.A, p.78). His recommendation; no quantified confidence. ^v1

## Summary

Perez develops a framework that separates the means to interrupt, authority to order interruption, evidence that should trigger it, and whose evidence counts. His empirical support combines an incident-corpus coding exercise with a governance-instrument survey. He recommends duties and evidence access at the locations where activity can actually be stopped, together with safeguards for failure.

**This lane's assessment:** this is a useful conceptual comparison for the present item, rather than evidence about a particular evaluator contract. A run may have a technical stop that the observer cannot invoke, or an authorized actor may receive too little information to know when to invoke it. The lab, API host and harness operator can therefore occupy different positions in the framework.

The paper's aggregate findings should not be converted into a shutdown failure rate for frontier evaluations. The relevant operational check remains narrower: read the governing engagement terms, identify the monitored surface and stop unit, and inspect whether cessation was verified. The primary hosted documentation gathered in this run supplies examples of those distinctions without validating the paper's historical coding.

The framework also helps define what a future review should establish. Seeing an alert, requesting a stop, receiving an API acknowledgement and confirming that all harmful activity ended are distinct events.

## Key numbers

- 972/1,213 (^f1); 7/40 (^f2); 5/24 purposively audited (^f3), with locations above.

## Methods and limits

Claude and Codex first-pass coding, author adjudication; full raw output not reproduced here. Public incident selection can miss quiet successful stops. A rule classifies distributed content harms as legal gaps; aggregate legal predominance depends partly on that choice. Agentic cases are a small subset. No proof of Irregular's terms follows from these data.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2609.22882) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2609.22882, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.

## 2026-10-19 — codex-1 — gpt-6 (Codex): shutdown-capability duties

**Provenance.** Delegated reader read the retained v2 full text, Part IV printed pp. 58–75, selected pp. 76–77, Part V pp. 78–86 and relevant supplement material. Root reran bib 2609.22882 successfully; title matched and retracted false. Existing topics retained. This supplements the existing note, not a new work. Primary laws are checked independently in their notes; categorical legal-survey conclusions below remain Perez's.

### Views

- Perez concludes of the instruments surveyed that "none requires anyone to confirm that a system has ceased to run" (IV.B(b), printed p. 73). Original nonexhaustive legal-survey assessment in v2, October 4, 2026; do not generalize it beyond the surveyed text or treat it as our independently established absence claim. ^c1stop-v1
- His proposal states: "A stop command must therefore be authenticated" (V.A, p. 79). He would connect duties at each actor-controlled interruption site, plans spanning cooperating firms, authority insulated from agent manipulation, evidence access, preserved records, narrow emergency powers, reasons, time limits, review and resumption conditions (pp. 78–81). Normative legal/technical design, not enacted law. ^c1stop-v2
- Perez distinguishes interruption at the model, tool interfaces, agent-program server, model-host server, processors and power (pp. 70–71). Stopping one may leave queues, other services and external effects active. He proposes redundant local manual controls, essential-service fallbacks and delay before irreversible actions as protection against failed stops (pp. 85–86). Conceptual mechanisms; no original reliability measurement for each. ^c1stop-v3

**Summary of the legal-baseline contribution.** Perez reads Article 14 as a provider design duty and Article 26 suspension as a distinct deployer duty; safe-state language alone does not specify cross-firm execution or restart criteria (pp. 62–63, 72–73). His institutional analysis supplies questions that literal button requirements leave open: which controlled site must stop, who authenticates the command, how dependencies cooperate, what evidence confirms cessation and who approves restart. His narrower discussion of public authority to invoke a built-in button must not become a blanket claim that regulators cannot cause operational cessation: his own footnote 173 recognizes recall can include disabling use under Article 3(16). This addition does not validate his full legal coding or incident statistics.
