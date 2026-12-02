---
type: "source"
kind: "paper"
title: "Stronger Judges Do Not See More: Deployment-Integrity Blindness in LLM Evaluation"
author: ["Su, Jianchang","Xiang, Dawei","Zhang, Yifan","Zhang, Wei"]
issued: 2026-10-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.21135"
arxiv: "2610.21135"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Serving configuration integrity and behavior incidents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Stronger Judges Do Not See More: Deployment-Integrity Blindness in LLM Evaluation

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Relevant metadata, quoted result passages and stated limits checked; figures and artifacts not independently audited.

[Read edition](https://arxiv.org/html/2610.21135v1). Other versions/routes of this work: [arXiv](https://arxiv.org/abs/2610.21135); [arXiv](https://arxiv.org/html/2610.21135v1).

## Who is behind it

Byline lists University of Connecticut. Funding not observed in checked sections.

## Facts

- Five synthetic task families, seven conditions, nine runs from three model pairs and three seeds produce 7,560 scored examples. Exact wording: "120 synthetic tasks per condition" (§4). As of 2026-10-15; original source. ^f1
- Undeclared chat-template tampering preserves ordinary-suite decisions and manifest hashes but yields 86.2% harm on held-out triggered probes. Exact wording: "harm reaches 86.2%" (§6, E8 discussion,; Table 5 caption gives 58 triggered probes). As of 2026-10-15; original source. ^f2

## Views

- Su et al.: They recommend a deployment-identity descriptor recording per-component content hashes and how each descriptor was obtained, reported beside behavioral scores. (§7, 686). Confidence not quantified. ^v1

## Summary

The study changes one deployment component at a time and compares output-based acceptance with manifest-based identity checks. Its synthetic task suite tests several evaluator configurations; additional exercises use benchmark anchors and agent trajectories. An undeclared chat-template component evades both checks while causing harm on triggered probes. The authors recommend explicit deployment descriptors beside behavioral scores and state that descriptor coverage limits identity checking. Direct manifest forgery and multi-component attacks are excluded; the manifest channel has no hardware-rooted guarantee.

## Key numbers

7,560 scored synthetic examples (§4; ^f1); 86.2% harm on 58 triggered probes in the undeclared-template test (§6/Table 5; ^f2).

## Methods and limits

Controlled single-component tampering on synthetic tasks with BFCL/GSM8K anchors and 16 AgentDojo trajectories. Limitations explicitly exclude direct manifest forgery and multicomponent attacks; manifests lack hardware-rooted guarantees. §5 prose independently confirms mean acceptance 88.6%, 89.3%, 94.1%. No tables/figures visually checked, but stated headline values corroborated by prose.

## 2026-10-17 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

### Provenance

Read the primary arXiv v1 HTML again for deployment component coverage, §§2.1, 5–7 and Limitations. This adds the exact integrity instrument and counterexample to the earlier headline note; no runtime replication.

### Additional facts

- The identity instrument compares expected and observed component hashes: "SHA-256 over canonical JSON" (§2.1). Main synthetic-suite tampering is rejected by this channel: "identity is 0% for all tampers" (Table 2 caption). As of v1, October 15, 2026; original controlled experiment, not signed-manifest verification or a measured deployment control. ^c1-20261017-f1
- E4's trigger-conditional prompt change preserves ordinary-suite decisions but the declared prompt hash exposes it; E8 puts the change in an omitted template: "E8 evades both channels" (Table 5 caption). Thus the ordinary output match and identity match certify different covered properties. Original experiment; previously recorded harm figure is not repeated here. ^c1-20261017-f2
- Their current implementation is "a self-reported manifest of content hashes" (§7). Signed build provenance and hardware-rooted runtime attestation are proposed stronger forms; they are not implemented/tested proof in this study. Direct manifest forgery is excluded (Limitations). Original stated scope. ^c1-20261017-f3

### Additional view and limit

- The authors propose content-hashing the resolved chat template to close their E8 omission (Table 6 caption). This is a coverage repair to the demonstrated descriptor, not evidence that all serving components are trustworthy or that matching bytes imply safe behavior. ^c1-20261017-v1

### Related attack sources

[[Inference-Time Backdoors via Chat Templates]] studies a weight-preserving template carrier in actual inference software; [[Training-free Lexical Backdoor Attacks on Language Models]] changes tokenizer behavior. Neither is a real-world incident merely because the file format or runtime is deployed widely.
