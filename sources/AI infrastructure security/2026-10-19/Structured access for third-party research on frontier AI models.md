---
type: source
kind: report
title: "Structured access for third-party research on frontier AI models: Investigating researchers’ model access requirements"
author: ["Bucknall, Benjamin S.","Trager, Robert F."]
issued: 2023
publisher: "Oxford Martin AI Governance Initiative and Centre for the Governance of AI"
link: "https://cdn.governance.ai/Structured_Access_for_Third-Party_Research.pdf"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Confidential access and security at external AI evaluators"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Structured access for third-party research on frontier AI models: Investigating researchers’ model access requirements

**Provenance.** October 2023 whitepaper, found by the assigned lead and the RUSI 2026 report. Read the taxonomy, executive summary, proliferation discussion, recommendations, limitations and interview methodology in the publisher-hosted PDF. No DOI or arXiv identifier was displayed for this work.

**Who is behind it.** Bucknall completed the work as a GovAI Winter Research Fellow; Trager lists Oxford Martin, GovAI and the Blavatnik School. They advocate enabling external safety research while controlling proliferation. Interviewees are anonymised; their expectations are expert views rather than measurements of security effectiveness.

## Facts

- The study used "A total of twelve interviews" (Appendix D, printed p.32). As of October 2023; original method. Six participants worked on alignment, four on evaluations and two on interpretability. This is a small purposive sample, not an evaluator-security survey. ^f1
- The taxonomy separates "Sampling", "Fine-tuning", "Inspecting", "Modifying" and "Meta" (Figure 2 and §2, pp.6–8). As of October 2023; original conceptual framework. It separates remotely offered functionality from possession of a downloadable model. ^f2

## Views

- Bucknall and Trager propose differentiated trust, confidentiality agreements, minimum necessary access and a prerequisite that researchers demonstrate "sufficient procedural and infrastructural safeguards" (§5.2, p.16). These are proposals, with no quantified security assurance. ^v1
- They warn that even output sampling can support imitation and that extensive activation access can permit approximate weight inference (§5.2, p.16; §6.2, p.18). Their statement that weights can be "(approximately) inferred" is a risk assessment, not an extraction experiment in this report. ^v2
- Their near-term research API deliberately excludes functionality to inspect or modify weights or activations because of sensitivity and immature methods (§6.1, p.18). They recommend a separate research service if security overhead would impair the commercial API (§6, p.17). ^v3

## Summary

The report treats access as a collection of functions rather than a choice between an ordinary API and an unrestricted weight download. It reviews published safety research and interviews researchers about what is needed for alignment, evaluations, interpretability and robustness. It finds that the useful access depends strongly on the research: many contemporary evaluations can operate behaviorally, whereas interpretability often needs internal inspection and intervention. A lack of architectural and training information also limits what researchers can infer from outputs.

The security contribution is the idea of minimally sufficient, differentiated access. Researchers could receive deeper functionality only after trust, project value and information-security safeguards are established. The authors also consider federated evaluation, mock interfaces and a trusted intermediary. Those approaches are presented as possible ways to manage the trade-off, rather than validated implementations.

Their recommended research API includes model information, logits, sampling controls, stable versions, flexible fine-tuning and model families. It does not yet include arbitrary access to internals. Thus this is not a recommendation to distribute frontier weights to evaluators. It also recognises that API functionality can itself expose sensitive information or enable imitation: keeping files on the developer's servers is only one part of protecting capability. Finally, it discusses compute costs, legal constraints around training data and the risk that access decisions entrench powerful firms. Nothing in this study establishes the actual contractual or technical conditions of a named laboratory's pre-release programme.

## Key numbers

- Twelve interviews, with research-area counts of six/four/two (Appendix D, p.32; f1).

## Methods and limits

Literature coding plus semi-structured interviews; themes and future-access needs depend on researcher selection and the 2023 state of evaluation science. No penetration test, executed access agreement, incident rate or model-theft probability is supplied.
