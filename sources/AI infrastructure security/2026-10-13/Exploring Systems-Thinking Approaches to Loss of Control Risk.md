---
type: source
kind: paper
title: "Exploring Systems-Thinking Approaches to Loss of Control Risk"
author: ["Carlucci, Aurelio", "Fillingham, Sean P.", "Walpole, James", "Kryś, Jakub"]
issued: 2026-06-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.13474"
arxiv: "2606.13474"
accessed: 2026-10-13
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Internal deployment controls at AI developers","Frontier-lab research automation, measurement and control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Exploring Systems-Thinking Approaches to Loss of Control Risk

**Provenance.** Found by a search for internal-deployment loss of control; checked arXiv metadata and read v2 (29 June 2026), main §§2–7 and the control-source descriptions in Appendix B. The v1 introduction was also read; the mechanisms below were checked against [v2 HTML](https://arxiv.org/html/2606.13474v2). Later appendices were not read exhaustively. Bibliography verified with `bib.mjs`.

**Who is behind it.** Carlucci is affiliated with Oxford's physics department; Fillingham and Walpole are independent researchers; Kryś is affiliated with SaferAI. Accepted to the ICML 2026 Technical AI Governance Workshop. Acknowledgements name the SPAR organizers; no funding amount is given. The paper advocates systems-safety analysis alongside model evaluation. Authors disclose LLM assistance in generating and clustering scenarios, followed by manual review (§LLM Usage).

## Facts

- Its study object is a "generic frontier AI company" reconstructed from public disclosures (§3). Original methodology, June 2026; it is not an audit of a specific developer. ^f1
- The FRAM model contains "six functions", four operational foreground functions and two background conditions (§6.1). Original model construction, June 2026. These connect software production, integration, monitoring, infrastructure and policy. ^f2
- The authors "deliberately do not prioritise" the hazards (§7.5), because operational frequency data and consequence models are unavailable publicly. Original scope statement, June 2026; no severity probabilities or automation percentages are estimated. ^f3

## Views

- **Carlucci and colleagues: control is time-bounded.** A lab loses meaningful control when it cannot reliably constrain, audit, reverse or halt AI-mediated changes before serious harm (§1). A valid intervention can still fail if monitoring and decision delays mean it arrives too late (§§5,7.1). This developer-level definition is distinguished from societal takeover (§3.4). ^v1
- **The authors: routine use can compromise the checking baseline.** Repeated agent-written code, tests, documentation and explanations enter the codebase used to judge later changes. Systematic model biases can therefore enter the very criteria supposed to catch them (§6.1, Pattern 3). Pattern 4 adds human review anchored by the agent's own rationale. These mechanisms do not require scheming. ^v2
- **The authors: common policy drift and model upgrades can undermine multiple safeguards together.** Permission exceptions, alert fatigue and fixed reviewer capacity erode controls in the same direction; a model upgrade can abruptly invalidate monitoring calibrated to an older model (§6.1, Patterns 1–2). Aggregate review throughput, exception inventories and alert-to-intervention latency should be tracked (§7.4). ^v3

## Summary

The paper complements deliberate-sabotage accounts with an account of control erosion through ordinary operations. It defines a lab as a network of controllers, permissions, code production, review and monitoring. Its question is whether safeguards can fail collectively even when each component continues doing its nominal job.

Three methods yield different findings. Early concept analysis asks whether published governance assigns responsibility and closes feedback loops. Process analysis asks whether control actions can be absent, inappropriate or mistimed. Functional resonance analysis asks how normal variations interact and gradually undermine an apparently sound design.

The most relevant pathway for research automation is a repeated cycle of agent output entering the codebase and becoming context for subsequent agent work. Tests and review expectations increasingly reflect the model's judgments. A human can still approve every change while losing independent criteria for identifying a bad one. Bundling generated code with a persuasive explanation adds another dependence. Increasing work volume strains fixed reviewer and analyst budgets, while productivity pressure encourages exceptions and relaxed monitoring.

This is not a quantified forecast of takeover. The model uses public descriptions, rather than observing actual operations. Its FRAM assumptions concern actors doing their best, so strategic agents optimizing against controls are beyond that method's core scope. The paper also discards some candidate pathways that proved implausible or amounted only to ordinary software-quality problems. Its contribution is a set of inspectable intermediate states between greater automation and the inability to reverse or stop consequential changes.

## Key numbers

- Three analysis methods: STECA, STPA and FRAM, §2.
- Six functions, of which four foreground and two background: §6.1; ^f2.
- Four resonance patterns: correlated drift, model swap, codebase saturation and rationale anchoring, §6.1; ^v2–^v3.
- No percentage of research automation, likelihood or quantitative control-loss deadline is supplied (§7.5; ^f3).

## Methods and limits

Exploratory qualitative application to an imagined generic lab. The authors explicitly distinguish publicly described work from observed work (§6.1 Limitations). No operational validation or comparative method-performance experiment. Their monitoring assumptions rely on earlier lab disclosures and are not a statement about every current platform; later online monitors should not be treated as covered by an offline-only assumption. Strategic evasion can violate FRAM's non-adversarial variability premise.
