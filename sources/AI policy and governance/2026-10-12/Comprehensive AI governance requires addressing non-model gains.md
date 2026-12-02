---
type: source
kind: paper
title: "Comprehensive AI governance requires addressing non-model gains"
author: ["Goemans, Arthur", "Altman, Dan", "Dreksler, Noemi", "Freund, Jonas", "Gandhi, Milan", "Wang, Zhengdong", "Cogan, Sarah", "Krier, Sebastien", "Brady, Demetra", "Ho, Lewis", "Dafoe, Allan"]
issued: 2026-05-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.00047"
arxiv: "2606.00047"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI policy and governance", "AI capabilities and trajectory"]
topics: ["Post-training scaling and capability elicitation"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Comprehensive AI governance requires addressing non-model gains

**Provenance.**
- What it is: an ICML 2026 position paper. The arXiv comment says "This paper has been accepted to ICML 2026 (Position paper track)" and links an OpenReview page, which was not opened.
- Titles: the arXiv listing and `bib` title it as above. The PDF is titled "Position: Comprehensive AI governance requires addressing non-model capability gains".
- Dates: arXiv shows v1 submitted on 1 May 2026, the only version (despite the 2606 identifier). The PDF footer says "Preprint. June 2, 2026."
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF (§§1–6 and the reference list) and checked every quote.
- Table 1's colour coding did not survive text extraction, so its cell-by-cell judgments are not recorded here.

**Who is behind it.**
- Nine authors are at Google DeepMind, including Allan Dafoe, Lewis Ho and Sebastien Krier. Noemi Dreksler and Jonas Freund are at the Centre for the Governance of AI.
- The paper has no funding, acknowledgements or competing-interests statement.
- Possible interest: authors at a frontier developer argue that governance should also reach downstream system providers, deployers, agents and clouds. That spreads obligations beyond developers like their employer. The paper keeps developer duties and names the risk that licensing favours incumbents, which limits this concern but does not remove it.

## Facts

- The paper names three ways model-level governance can fail: "(“elicitation failure”)", "(“mitigation failure”)" and "(“overhang cost”)" (§2, p.2). It addresses only the first: "we will focus on the first governance failure mode, arguing that pre-deployment elicitation alone may become structurally inefficient" (§2, p.2). ^f1
- Taxonomy: inference gain, systems gain and asset gain. Systems gain is defined broadly, as "capability improvements associated with bespoke post-training enhancements, such as fine-tuning for a narrow use case, scaffolding, or tool use" (§2, p.2). Narrow fine-tuning therefore counts as a "non-model" gain under the authors' definition. Embodiment, continual learning and diffusion effects are treated as future gains (§3.4). ^f2
- Inference-gain examples, repeated from other work: "recursive self-aggregation enabled Qwen3-4B-Instruct-2507 to perform on par with larger reasoning models such as o3-mini (high)" (§3.1, p.3; citing Venkatraman et al. 2025). Also "DeepSeek-V3.2 outperformed the generally superior Gemini 3 on a series of prominent benchmarks by using between 1.5 and 2.5 times more tokens" (§3.1, p.3; citing DeepSeek-AI 2025b). Neither original was read. ^f3
- Systems-gain example, repeated from Anthropic's 2026 report: "The complex Claude Code scaffold built by a Chinese state-sponsored group in the fall of 2025 is a case in point" (§3.2, p.4). ^f4
- Asset gain is hard to size. The authors cite work showing "specialised data sets can yield performance improvements equivalent to scaling pre-training compute by a factor of 1000" (§3.3, p.4; citing Davidson et al. 2023). ^f5
- The proposed elicitation question: "what capabilities can an actor with given resources elicit over a given timespan?" (§4.1, p.5). ^f6
- "we do not expect model-level governance to become redundant" (§4, p.5). Table 1 is labelled as showing only "preliminary usefulness of a governance strategy" (p.6). ^f7
- On cloud governance: "the commercial, technical, and legal feasibility of cloud-level governance has yet to be investigated in depth" (§4.2.4, p.7). ^f8

## Views

- **Goemans et al.: the returns to model-level governance may fall.** Model-level governance should be "complemented rather than replaced", and "the relative returns to model-level intervention may diminish as non-model gains grow in significance" (§1, p.1). To the objection that base models still set the ceiling, they reply that "as the floor of accessible capabilities rises, the space of actors who can achieve dangerous outcomes expands—even if the absolute ceiling remains at the frontier" (§5, p.8). Most of the empirical support is cited from other work. ^v1
- **The authors: system providers should carry duties only above an uplift bar.** "When system integration provides significant uplift in the model’s capabilities, system providers become an important node in frontier safety" (§4.2.1, p.6). For ordinary applications, "It may not be feasible or useful to require these providers to engage in frontier safety practices" (§4.2.1). They admit that picking out the relevant providers is hard and give no threshold for "significant uplift". ^v2
- **The authors: entity governance is a foundation, not a solution.** "Entity governance is best understood as a foundational layer rather than a standalone solution" (§4.2.2, p.6). Its weaknesses are open-weight and decentralised development, licensing that favours incumbents, and drift into formalistic compliance. ^v3
- **The authors: forecasting is not yet reliable.** "Currently, it is difficult to make forecasting load-bearing for frontier safety" (§4.1, p.5). They call for nowcasting and forecasting the gap between base and enhanced models. ^v4
- **The authors' calls to action (§6, p.8):**
  - measure non-model gains;
  - monitor public channels and agent benchmarks after deployment ("Model developers and deployers may consider monitoring public channels (Github, arXiv, social media) and agent benchmarks");
  - invest in forecasting capability overhang;
  - research system, entity, agent and cloud governance.
  
  They argue that waiting until model-level governance visibly fails "risks leaving the governance ecosystem unprepared" (§5). ^v5

## Summary

The paper challenges the assumption behind most frontier AI rules: that a model's dangerous capability is set at training and can be measured before release. The authors call capability that comes from outside training "non-model gains". There are three current kinds:
- **Inference gains:** more test-time compute, which can let small or open models approach frontier ones.
- **Systems gains:** scaffolds, tools and narrow fine-tunes. These are cheap and spread freely once a recipe is known.
- **Asset gains:** pairing a model with restricted data, expertise or hardware, mostly available to governments.

Embodiment, continual learning and aggregate diffusion effects are flagged as future sources.

Because of these gains, a release-time evaluation may understate what downstream actors can later get out of a model. The authors suggest four upgrades to model-level governance: threat-model-based elicitation standards, elicitation partnerships (including with national-security holders of restricted assets), continuous post-release monitoring, and overhang forecasting. Beyond the model, they survey system, entity, agent and cloud governance, with societal resilience as a backstop. Cloud monitoring is presented with privacy, legal and commercial caveats, not as a ready programme.

The paper is a framing and agenda piece. It does not estimate how much dangerous capability each kind of gain contributes today, and it does not test any intervention.

## Key numbers

- 3 failure modes, of which 1 is addressed (§2).
- 3 current and 3 future kinds of non-model gain (§§2–3.4).
- 1.5 to 2.5 times more tokens: the DeepSeek-V3.2 vs Gemini 3 example (§3.1, cited).
- A factor of 1000: compute-equivalent gain from specialised data (§3.3, cited from Davidson et al. 2023).
- 5 governance layers beyond the model: system, entity, agent and cloud governance, plus societal resilience (§4.2).

## Methods and limits

- A conceptual position paper. Its examples are illustrative and mostly taken from other work, and there is no estimate of how big each gain is.
- The "non-model" boundary includes narrow fine-tuning, which changes weights. Use the authors' definition, not the intuitive one.
- There is no operational threshold for when downstream uplift should trigger duties.
- Table 1's judgments are explicitly preliminary, and their colours were lost in extraction.
- Possible author interest, as noted above. GovAI co-authorship adds some independence.
