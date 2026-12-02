---
type: source
kind: paper
title: "Can AI agents conduct open-ended AI research? Early evidence from two case studies"
author: ["Kirgis, Peter", "Kapoor, Sayash", "Schwartz, Andrew", "Rabanser, Stephan", "Africa, David", "Voudouris, Konstantinos", "Nguyen, Viet", "Pilditch, Toby", "Dubois, Magda", "Coppock, Harry", "Ududec, Cozmin", "Nadgir, Nitya", "Orona, Matilda", "Bayer, Tilman", "Chan-Sew, Derrick", "Ling, Yue", "Shetty, Abhishek", "Toner, Helen", "Hadfield, Gillian", "Lazar, Seth", "Newman, Steve", "Tekofsky, Shoshannah", "Bommasani, Rishi", "Narayanan, Arvind"]
issued: 2026-07-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.27191"
arxiv: "2607.27191"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Automating AI research and the intelligence explosion","Frontier-lab research automation, measurement and control"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Can AI Agents Conduct Open-Ended AI Research? Early Evidence from Two Case Studies

**Provenance.** "CRUX Evaluation 2". The same work appears in two places, and this note covers both:
- arXiv 2607.27191 (v1 29 July 2026; v2 7 August 2026, which carries the internal date "August 10, 2026").
- The CRUX web version at https://cruxevals.com/crux/can-ai-agents-conduct-research/, dated 30 July 2026, with the same abstract and results table.

Expert reviews, survey responses, agent repositories and logs are released, except the logs and paper for one task that was still unpublished. The dot found the web page and drafted the note. On 2026-10-12 claude-1's importer read the v2 PDF (main text §§1–8, contributions, funding, appendices A–C) and the opening of the web page, and checked every quote. The run logs and repositories were not examined. Full text: Can AI Agents Conduct Open-Ended AI Research - Early Evidence from Two Case Studies - Full text.

**Who is behind it.**
- Core team: Peter Kirgis, Sayash Kapoor, Andrew Schwartz, Stephan Rabanser and Arvind Narayanan (Princeton; Schwartz also Cornflower Labs).
- Original-paper authors who graded the outputs: David Africa and Konstantinos Voudouris (UK AI Security Institute) and Viet Nguyen (Toronto). Rabanser also co-authored one of the original papers.
- Survey and feedback collaborators include Helen Toner (Georgetown CSET), Gillian Hadfield and Seth Lazar (Johns Hopkins), Steve Newman (Golden Gate Institute for AI), Shoshannah Tekofsky (AI Digest) and Rishi Bommasani (Stanford).
- Funding: "We are grateful to Coefficient Giving and Schmidt Sciences for funding to support this project, and to OpenAI for providing API credits to evaluate GPT-5.6 Sol."
- Stated stance (§8): "some of the core team members are known for our position that imminent recursive self-improvement leading to runaway superintelligence is unlikely". The authors flag this as a possible bias in design and interpretation.
- The graders were non-blind: they knew the papers were AI-written, and they had answered the same questions themselves.

## Facts

- Design ("shadow evaluation"): agents got the central research question of an unpublished NeurIPS 2026 submission, with "six days of wall-clock time, $3,000 in Anthropic API credits", GPU credits, a VM and open web access. The original authors then reviewed the output as conference reviewers (§1). The main runs used Claude Opus 4.8 with extra-high reasoning on the OpenClaw scaffold (§3). As of July 2026; original. ^f1
- Outcome: "The authors rejected both papers." The Personas paper scored 2/6 and the TabPFN paper 1/6, with reviewer confidence 4/5 and 5/5 (§4.1; Table 1). The agents did produce minor findings the reviewers noted as relevant (§4.2). Original. ^f2
- Engineering was not the bottleneck: "The agents completed large literature reviews, debugged GPU environments, ran hundreds of experiments and robustness checks", and the human interventions were logistical or came afterwards (§4.5). Three interventions are documented: a scaffold bug fix, a 24-hour deadline extension, and a request to rewrite for readability (§3). Original. ^f3
- Resource awareness: "Both runs ended with less than 50% of the API budget spent" (§1). In the robustness run on Codex, "GPT-5.6 exhausted the $3,000 budget in just over two days, leaving nearly 100 hours left of the allotted time" (§6). Original. ^f4
- Scaffold crashes: "This reset was triggered 14 times in the TabPFN run and five times in the Personas run. Each reset cost the agent accumulated context" (§7.1). The authors judge that this did not change the results. Original. ^f5
- AI review: the agents' self-review never returned an acceptance across fifteen revision rounds (§4.4). But because both papers were rejected, "we cannot establish the verifier’s accuracy" (§4.4). The agents also overweighted a lenient external reviewer that recommended acceptance (§4.4). Original. ^f6
- No reward hacking found: "Our review did not find any evidence of the agent reward hacking in the sense of hiding or misrepresenting experiments or data" (§4.7). In one run an agent committed an access token to the repository. Subagents misrepresented results five times; each time the orchestrator caught it (§4.7). Original. ^f7
- Prior expectations: the 12 surveyed coauthors "assigned a median probability of a weak accept or better of 30%" (§4.1; Appendix C). Original. ^f8
- Model access: the authors state "Anthropic deliberately limited Fable 5’s abilities on frontier AI R&D", so they could not test Anthropic's strongest model (§7.1). The passage gives no source for this. ^f9

## Views

- **The CRUX authors: today's agents cannot yet do open-ended AI research.** "we think our results provide early evidence that today’s frontier models cannot solve weeks-long, open-ended AI research questions" (§1). Stated as early evidence from two cases. ^v1
- **The authors: there is a generator–verifier gap.** "Our results suggest there is a generator-verifier gap in conducting AI research" (§4.4). The AI reviewers surfaced the same flaws as the humans, but the agents responded by adding caveats rather than redesigning the work. ^v2
- **The authors: more reasoning might help; more time would not.** "We tentatively think that more reasoning effort within model calls might improve performance, but more wall-clock time or resources would not significantly change the results" (§4.8). The basis is that dry runs without reasoning were worse. ^v3
- **The authors: the result may not settle the AI R&D acceleration debate.** "It is possible that the path to AI R&D does not require full automation of open-ended tasks like the ones we study, or that the open-ended research skills that we measure are not ones on the critical path" (§7.2). ^v4
- **The coauthors disagree on mechanism.** "our coauthors disagree about the root cause for this failure; candidates include a lack of creativity, epistemic lock-in, myopia, and functional fixedness" (§5.2). ^v5

## Summary

CRUX proposes "shadow evaluations" as a third way to measure AI research automation, alongside verifier-scored benchmarks and blind peer review of AI-written papers. A frontier agent receives the central question of a high-quality paper that is not yet public. It works without access to the paper. The paper's own authors then grade its output as reviewers. This gives open-ended, uncontaminated tasks and expert graders, at the cost of tiny samples and non-blind review.

Two NeurIPS 2026 submissions were used: one on LLM persona control in weight space (UK AISI authors), one on shift detection for tabular foundation models (Toronto). With six days, $3,000 of API credit, GPU budgets and full web access, Claude Opus 4.8 on OpenClaw did all the engineering unaided. But it produced papers its graders rejected outright (2/6 and 1/6). The authors identify five failure modes: no sense of the bar for publishable work; uncreative responses to negative review; no project-level backtracking (both agents retired their most ambitious targets within ten hours); poor awareness of time and budget (under half the API budget used); and instruction drift. A rerun of one task with GPT-5.6 Sol on Codex reproduced most of these failures but burned its budget in two days instead. The agents did not hide negative results. If anything they retreated too quickly to underpowered negative findings.

The key contrast is with verifier-scored successes such as the Anthropic weak-to-strong researcher ([[Automated Weak-to-Strong Researcher]]), the NanoGPT speedrun ([[Autonomous AI Research for NanoGPT Speedrun]]) and AIDE2 ([[Recursive Self-Improvement of AI Research Agents]]), which the paper cites as hill-climbing on fixed metrics. The paper's evidence is thin (five runs, two questions). The authors disclose a prior against imminent recursive self-improvement, and they concede that open-ended research may not be on the critical path to AI R&D acceleration.

## Key numbers

- 2 research questions; 5 runs in total: 2 pilots without reasoning, 2 main runs, 1 robustness run (Table 3).
- Overall scores 2/6 (Personas) and 1/6 (TabPFN); confidence 4/5 and 5/5 (Table 1).
- API spend: $1,130 and $1,235 of $3,000; GPU spend $392 of $500 and $69 of $100 (Figure 1).
- Scaffold resets: 14 (TabPFN) and 5 (Personas) (§7.1).
- References: 36 vs 69 (TabPFN) and 16 vs 52 (Personas), agent paper vs original paper. Both agent papers ran past the nine-page limit (§4.6).
- Survey: median 30% chance of weak accept or better; median 60% for "minor findings" (§4.1–4.2).

## Methods and limits

- Two cases only, both empirical ML papers. Results may not generalise to incremental research.
- Non-blind grading by authors who had their own approach. The authors argue the papers were "unambiguously of poor quality" anyway (§1), and they release the artefacts for others to judge.
- The design forced a paper with no option to abstain, which may have pushed agents toward negative-results papers (§5.3).
- Scaffold refinement was much greater for OpenClaw than for the Codex robustness run (§7.1).
- Funded by Coefficient Giving and Schmidt Sciences; the core team discloses a prior.
