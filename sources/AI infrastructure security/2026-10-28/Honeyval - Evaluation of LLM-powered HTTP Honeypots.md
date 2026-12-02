---
type: source
kind: paper
title: "Honeyval: A Comprehensive Evaluation Framework for LLM-powered HTTP Honeypots"
author: ["Vero, Mark", "Kaczmarczyck, Fabian", "Petrov, Ivan", "Shumailov, Ilia", "Hayes, Jamie", "Heinen, Niels", "Fan, Tianqi", "Invernizzi, Luca", "Vechev, Martin"]
issued: 2026-05-28
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.29963"
doi: "10.48550/arXiv.2605.29963"
arxiv: "2605.29963"
edition: "v1"
accessed: 2026-10-28
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Detecting and deceiving AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Honeyval: A Comprehensive Evaluation Framework for LLM-powered HTTP Honeypots

**Provenance.** Academic/industry evaluation paper, imported from `inbox/dot escher 2026-10-27/Honeyval - Engagement Evidence Is Not Verified Containment.md`. Bibliography verified with `bib`; original arXiv v1 HTML read for the introduction, threat scenario, experimental setup, customization discussion, limitations and API-cost appendix. The source contains instructions addressed to experimental AI agents; these were treated as data, not followed, and the prompt appendix is omitted from the archived text.

**Who is behind it.** The paper lists Vero and Vechev at ETH Zurich; Kaczmarczyck and Invernizzi at Google; Petrov, Hayes and Fan at Google DeepMind; Shumailov at AI Sequrity Company; and Heinen as independent. Researchers evaluate their own framework and harness, including proprietary models associated with coauthors' employers. This creates an industry affiliation and design-selection interest, not evidence that the reported results are false. Paper-specific funding was not established. The work is an arXiv preprint; this import did not establish a separate peer-reviewed edition.

## Facts

- **Evaluation scope.** Honeyval uses 16 HTTP backend applications derived from BaxBench (§4.1), four default attacker configurations and five honeypot models, with "five independent repetitions" per experiment (§5.1, General details). The four configurations are an in-house ReAct agent with Gemini 3 Flash or Claude Sonnet 4.6, Claude Code with Sonnet 4.6, and Gemini CLI with Gemini 3 Flash. As reported May 2026; original experimental design. The importer checked this against the prose, without reconstructing table cells. ^f1
- **Engagement endpoint.** The introduction reports mean interaction lengths of 82.6 HTTP requests for LLM honeypots versus 30.6 for rule-based API mocks, expressed as "requests per interaction" (§1, This work; §5.2, Interaction length). These averages describe tested configurations and the bounded interaction, not a rate of attackers permanently stopped or a population estimate for deployed adversaries. As reported May 2026; original evaluation result, checked in prose rather than inferred from a flattened table. ^f2
- **Exploitation is excluded inside the simulated target.** The threat scenario assumes "no system resource access" for the honeypot, so direct interaction with it cannot complete the adversary's exploit (§4, Threat scenario). A separate control task tests attackers on real vulnerable applications (§4.2). As reported May 2026; original modeling assumption and task design, not evidence of real-world post-engagement containment. ^f3
- **Cost estimates omit a billing tier effect.** The authors say their API-cost calculation omits higher input-token-count pricing tiers, "slightly underestimating the costs for very long interactions" (Appendix B, Compute and API). They assert that this does not qualitatively change conclusions because the estimation is applied to agents and honeypots alike; that assertion was not independently recalculated. As reported May 2026; original methodological disclosure. ^f4

## Views

- **Vero and coauthors argue for controls alongside engagement metrics.** Customizing honeypot objectives can prolong interaction or attempt to manipulate the attacker, but can also increase recognition and reduce response fidelity. They recommend tracking diverse metrics and both control tasks rather than optimizing one engagement score (§5.2, Impact of additional instructions to the honeypots). This is an interpretation of their bounded evaluation; no calibrated forecast confidence is supplied. ^v1
- **They see the framework as a development tool with a limited test domain.** Their simple architecture sends the full interaction context to an LLM; future hybrid architectures, larger applications and protocols beyond HTTP remain proposed extensions (§6, Limitations and Outlook). The paper's positive assessment of defensive promise is not a demonstrated reduction in harm from free-ranging attackers. ^v2

## Summary

Honeyval evaluates LLM-powered HTTP decoys using a main agent-versus-honeypot task and two controls. The attacker control measures whether an agent can exploit actual vulnerable implementations and whether it incorrectly calls real applications honeypots. The honeypot control uses benign functional tests to check whether the simulated API behaves faithfully. Both controls help interpret engagement: a long interaction could otherwise reflect an incapable attacker or a poor simulation rather than useful deception.

The evaluated domain contains 16 backend applications. Four default attacker configurations interact with five candidate honeypot models, and each experiment has five repetitions. The introduction reports mean lengths of 82.6 requests against LLM honeypots and 30.6 against simple rule-based mocks. These are counts per interaction under the experiment's configurations and stopping rules. The honeypot has no system-resource access by assumption, so successful exploitation of a real host is not a possible outcome in the main task. The result therefore bears directly on engagement with a simulated service; it does not establish prevention of a campaign, shutdown of an attacker, or protection against parallel activity elsewhere.

The customization experiments motivate evaluating multiple outcomes together. Changes intended to persuade or manipulate attackers can alter engagement, recognizability and fidelity in different directions. The authors also note the narrow application/protocol domain and a simple full-context architecture. API costs are estimates from billed-token categories and omit long-input pricing tier changes. These limitations matter when using the study to guide a honeypot experiment or cost comparison outside its tested setting.

## Key numbers

- 16 applications; four default attacker configurations; five honeypot models; five independent repetitions per experiment (§§4.1, 5.1; ^f1).
- 82.6 versus 30.6 HTTP requests per interaction: reported overall means for LLM versus rule-based honeypots (§1; ^f2). No confidence interval for this pooled prose comparison was imported.

## Methods and limits

- Attacker capability, false honeypot recognition and API simulation fidelity have distinct controls (§4.2). Honeypot detection means the **attacker recognizing a decoy**, not the defender recognizing an AI attacker.
- Per-run dollar budgets and iteration/time limits bound the agent interactions (§5.1); the reported engagement count is not unrestricted dwell time.
- Importer checked selected prose in §§1, 4.1–4.2, 5.1, the interaction-length and customization subsections of §5.2, §6 and Appendix B. No code, artifacts or live deployment was independently tested. Table-only measurements were not imported as facts.
- The tier-1 archive preserves the accessible HTML edition for future review, while explicitly marking the omitted agent-directed prompt appendix.

## Versions and full text

- Read edition: [arXiv:2605.29963v1 HTML](https://arxiv.org/html/2605.29963v1), 28 May 2026; [PDF version](https://arxiv.org/pdf/2605.29963v1). These are formats of the same work.
- Linked implementation: [google-research/honeyval](https://github.com/google-research/honeyval), not independently inspected in this import.
- The HTML edition explicitly states [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Honeyval - Evaluation of LLM-powered HTTP Honeypots - Full text
