---
type: source
kind: report
title: "Safeguarded AI: Programme Thesis v2.0"
author: ["Ammann, Nora", "Advanced Research and Invention Agency"]
issued: 2026
publisher: "Advanced Research and Invention Agency (ARIA)"
link: "https://aria.org.uk/media/nusn1or5/safeguarded-ai-programme-thesis-v2_accessible.pdf"
report-number: "v2.0"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Guaranteed-safe AI proposals","Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Safeguarded AI: Programme Thesis v2.0

**Provenance.** Followed the [current programme page](https://aria.org.uk/opportunity-spaces/trust-everything-everywhere/safeguarded-ai) to its accessible 18-page thesis. Read the update, technical areas, impact/open questions and application appendix. The thesis identifies May 2026 as its writing date (PDF p.5). Locations below count the cover as PDF p.1. Original 2024 thesis is another edition linked from the programme page; not reread here. Full text wanted.

**Who is behind it.** UK public research funder ARIA and its Programme Director Nora Ammann. The source is authoritative about its programme decisions and funds, but describes hoped-for outcomes of its own funding. It is not an independent evaluation of achieved assurance.

## Facts

- ARIA reallocated "£18m" originally intended for ML fine-tuning to tooling, while judging "timely international consensus" around gatekeepers less likely (PDF pp.1–2). Original programme decision and assessment, May 2026. ^f1
- The programme began in "mid-2024" and is scheduled to finish at the "end of 2027" (PDF p.5). Original programme schedule, May 2026; not a guaranteed readiness date. ^f2
- The thesis asks whether frontier models remain "reasonably steerable through 2030" (PDF p.14). Original open assumption, May 2026, not an assurance claim. ^f3

## Views

- Ammann/ARIA target verified artifacts at agent-fleet scale, with small trusted checkers and humans auditing specifications and assumptions (PDF pp.7–10). They expect this could remove some per-step human oversight, while acknowledging uncertainty about reliability, scope and operational adoption. ^v1
- The original consensus-driven gatekeeper route is judged less timely; the revised route prioritizes resilience and cyber verification (PDF pp.1–2,11–14). Its success still depends on agent reliability, effective human audit, institutional acceptance and maintaining assurance after integration. ^v2

## Summary

The revised programme aims to make mathematical assurance practical for fleets of AI workers. Rather than trusting their output directly, an open tooling layer supports structured models, specifications, proof certificates, parallel checking, versioned collaboration and human review. It concentrates technical trust in small checkers and substantive trust in the models and specifications that humans must inspect.

The revision matters because it changes the route to the proposed end state. The original programme aimed to demonstrate safe economic applications and thereby build consensus that powerful AI should operate through verifiable gatekeepers. Faster-than-expected capability progress and less plausible timely international consensus motivated reallocating the fine-tuning budget and focusing applications on cybersecurity. The programme's current website additionally attributes the pivot to high-risk dual-use AI becoming openly available; that is ARIA's stated interpretation, not a technical disproof of GSAI.

The new strategy seeks useful verified components and a reusable assurance ecosystem even if universal gatekeeper adoption does not arrive in time. It extends from software to concurrent systems, microelectronics and eventually cyber-physical control with main, monitor and backup controllers.

Its open questions remain substantive. AI assistance must actually improve verification workflows without blind trust. Humans must retain enough understanding to audit assumptions at much higher throughput. Certificates must remain linked to actual deployed systems across organizational boundaries. Adopters and maintainers must preserve those claims during integration. The thesis treats demonstrated proof points and later ecosystem adoption as separate outcomes.

## Key numbers

- £18m reallocated (PDF pp.1–2; ^f1).
- Mid-2024 to end-2027 programme schedule (PDF p.5; ^f2).
- 2030 steerability question (PDF p.14; ^f3), not a forecast of success.

## Methods and limits

Programme design and declared resource decisions. No representative measurement of fleet-level safety, cost, adoption or complete assurance. Synthesis depends on model/specification audit; verification alone does not cover unmodelled phenomena or institutional capture. The scheduled programme finish is not equivalent to completed infrastructure replacement.

## 2026-10-16 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance and editions.** Read the current page's linked original [accessible thesis](https://aria.org.uk/media/s1sght12/programmethesis-safeguarded-ai-accessible.pdf), whose cover says v1.1, and the [standard v1 PDF](https://aria.org.uk/media/3nhijno4/aria-safeguarded-ai-programme-thesis-v1.pdf), whose cover says v1.2 and copyright is 2024. These are retained here as earlier editions of this work, not new source notes. Their opening update says the first v1.0 appeared in February 2024. The exact February v1.0 was not retrieved: the old wp-content URL failed. Do not attribute later edits in v1.1/v1.2 to the unretrieved February text. The accessible document's file metadata suggests V1.2 but its visible cover says v1.1; the cover governs this description.

### Facts from earlier editions

- v1.2 describes three areas: scaffolding, machine learning and applications, with a goal of demonstrating performance and robustness in at least one valuable narrow domain (pp.2,4,6–9). Its opening update broadened TA2 to include estimates with “merely asymptotic correctness guarantees” and moved sociotechnical integration to TA1.4 (p.1). As of the copyright-2024 v1.2 edition; original plans and revisions, not achieved capabilities. ^f-c1-20261016-v1-architecture
- The earlier theory of change targets consensus and a cooperative strategic equilibrium; its illustrative conditions include “<15 years” and “>5%” of unconstrained AI's potential value (v1.2 p.6). These are model assumptions/targets rather than measured results or economic forecasts. ^f-c1-20261016-v1-equilibrium

### Views and edition comparison

- Dalrymple's v1.x thesis argues that demonstrating useful safeguarded applications could make a cooperative path attractive; success depends on scientific tractability, adoption and strategic incentives. The v2 pivot changes that route toward infrastructure assurance. This comparison does not infer that the original proposal was experimentally falsified. ^v-c1-20261016-v1-route

### Summary of the earlier thesis

The intended gatekeeper workflow uses frontier systems to help create mathematical world models and safety specifications, establish probabilistic bounds/certificates, and adapt learned controllers for verifiability. Domain experts audit models and specifications. The programme proposes successively building a representation/tooling stack, ML capabilities to use it, and demonstrators in cyber-physical applications. Its targets are conditional on model adequacy and operational deployment, not an unconditional proof that arbitrary AI is safe. The opening revision already expands beyond strictly sound finite proofs to some asymptotic inference methods. Later descriptions of the whole original programme as a single uniform proof standard therefore lose an important qualification.

