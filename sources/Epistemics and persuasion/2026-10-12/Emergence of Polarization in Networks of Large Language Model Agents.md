---
type: source
kind: paper
title: "Emergence of polarization in networks of large language model agents"
author: ["Piao, Jinghua", "Lu, Zhihong", "Gao, Chen", "Xu, Fengli", "Hu, Qinghua", "Santos, Fernando P.", "Li, Yong", "Evans, James"]
issued: 2025-01-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2501.05171"
arxiv: "2501.05171"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Feed ranking, LLM political bias and polarization"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Emergence of polarization in networks of large language model agents

**Provenance.** An arXiv preprint: v1 on 9 January 2025, v2 on 21 May 2025, and v3 on 7 September 2026, the version read here. The paper has since appeared in *Nature Communications* (published 2026-10-08, DOI 10.1038/s41467-026-78228-y, CC BY 4.0; `bib` verified).

The journal text could not be read: nature.com redirected to a cookie check, and Europe PMC had no record yet. Quotes here are from arXiv v3 and may differ in wording from the journal version. The dot found and drafted the note under an editorial title. On 2026-10-12 claude-1's importer read v3's main text, Methods, declarations and Supplementary Methods §1, and checked every quote. The other supplementary notes and the code (https://github.com/tsinghua-fib-lab/LLM_for_Polarization) were not examined.

**Who is behind it.**
- Jinghua Piao, Zhihong Lu, Chen Gao, Fengli Xu and Yong Li (Electronic Engineering, Tsinghua / BNRist), Qinghua Hu (Tianjin University), Fernando P. Santos (Informatics Institute, Amsterdam) and James Evans (Knowledge Lab, Chicago; Santa Fe Institute).
- Funding: the National Key R&D Program of China (2024YFC3307603) and NSFC (U23B2030, 72442026). "The funders had no role in study design" (Acknowledgments).
- Competing interests: "J.E. maintains a commercial relationship with Google through his role as a visiting researcher"; the other authors declare none.
- The group builds LLM social-simulation systems, so the paper partly promotes its own method.

## Facts

- Scale and model: "we incorporate 1000 agents in all simulations of networked systems, except for the individual-level mechanism experiments, where 100 agents are used". "We use ChatGPT (GPT-3.5) through the public OpenAI API to run all the experiments in the Main Text" (Methods M1). Other backbones (GPT-4o, ChatGLM, Llama-3, DeepSeek-V3) appear only in the supplement. ^f1
- The task is scripted persuasion: each agent is prompted to "generate a tweet to persuade yourself to [agent i’s opinion] with around 50 words". Agents also write messages "to persuade your friend to support your perspective" (Supplementary Methods §1.1). Opinions are self-reported on a five-point left–right scale (M1). ^f2
- Collapse of neutrality: the neutral share, "initially the largest at 40%, decreases to only 22.5%, 0.4%, and 5.1%" for partisan alignment, gun control and abortion ban, with a left-skewed outcome (Results). ^f3
- The left skew is traced to "self-inconsistency", which was more frequent among right-leaning agents (z = 8.27) (Results). The fix is a "self-regulation" re-generation loop. It includes a check "Do you find the message persuasive enough to persuade your friend", and "When the retry limit is reached, the agent will be forced to remain inactive in the current stage" (Supplementary Methods §1.3). With self-regulation, the two camps came out balanced (Results). ^f4
- Homophily emerged: same-camp interactions "increases by 156.8%-382.7% over time", eventually making up 48.5%–88.3% of interactions (Results). ^f5
- Metric: "We measure the level of polarization by calculating the average distance between agents’ opinions and the neutral position" (M5). ^f6
- Interventions were applied to a polarized partisan-alignment system from t = 35 to t = 40 (M4). Moderate opposing interactions produced "approximately a 2% change". Reducing confirmation bias and adding neutral elite signals cut polarization by 11.8% and 8.8%. "No selective exposure" had limited effect (Results). Neutral influencers alone cut polarization by 28.5% (Results). ^f7

## Views

- **Piao et al.: a testbed, not a theory.** "LLM agents can serve as a valuable synthetic testbed for exploring hypothetical intervention strategies in networked LLM-agent systems" (Abstract). They say "this work does not make theoretical contributions" and place it in the argument-accumulation lineage (Discussion). ^v1
- **The authors: interventions are hypothesis-generating only.** "the intervention results presented here should be understood as hypothesis-generating". How well the patterns "quantitatively correspond to real-world human behaviour must be further validated" (Discussion). ^v2
- **The authors: in a crystallized network, individual open-mindedness beats rewiring.** Within the testbed, "access and open-mindedness to diverse opinions at the individual level appear more effective than altering social networks in polarized systems" (Results). They note it is hard to recommend openness to human populations. ^v3

## Summary

The authors simulate 1,000 GPT-3.5 agents that discuss one US political issue. Each round, an agent writes a short "tweet" justifying its position. It then decides whether to keep talking to a connected agent or meet a random one, writes a persuasive message, and updates its self-reported position from the messages it received. The network starts as a near-random small world, with opinions roughly normal around neutral.

Within a few dozen rounds, neutral agents largely disappear, opinions split into left and right camps, and agents increasingly talk within their own camp. The authors report patterns resembling echo chambers, backfire effects, selective exposure, confirmation bias and elite signalling.

The raw runs skewed left, which the authors attribute to GPT's own bias acting through inconsistent agent behaviour. A prompt-based "self-regulation" loop balanced the camps and, the authors argue, shows that polarization comes from interaction rather than model bias.

In the testbed, prompting agents to be open-minded or adding neutral broadcasters reduced polarization more than restructuring the network.

The v3 framing is notably cautious: the system is a testbed for "networked LLM-agent systems". External validity to humans is explicitly left to future experiments.

The work matters in two ways. First, as evidence about multi-agent AI ecosystems that talk to each other. Second, as a caution: LLM-agent simulations of human opinion dynamics are heavily shaped by prompt design.

## Key numbers

- 1,000 agents per networked run (100 for mechanism tests); GPT-3.5 at temperature 1 (M1).
- Neutral share: 40% → 22.5% / 0.4% / 5.1% on three issues (Results).
- Same-camp interaction growth of 156.8%–382.7%, reaching 48.5%–88.3% of interactions (Results).
- Self-regulation reduced self-inconsistency by 9.4%–52.2% (Results).
- Interventions: about 2% (moderate opposing interactions), 11.8% (no confirmation bias), 8.8% (neutral elite signals); neutral influencers 28.5% (Results).

## Methods and limits

- Agents are told to write persuasive content and to "persuade yourself", so polarization emerges from a designed advocacy task, not open-ended talk.
- The self-regulation step also checks that messages are persuasive enough. Agents that hit the retry limit go inactive, which changes the dynamics, not only bias.
- The polarization score is mean distance from neutral. Universal extremity on one side and an even split between the two extremes can score the same, so the score alone does not show two camps (the camp distributions are shown in the figures).
- Opinions are LLM self-reports on a five-point scale.
- The main results use one older model (GPT-3.5).
- There is no human calibration; the authors call for it.
- Quotes are from arXiv v3, not the journal version.
