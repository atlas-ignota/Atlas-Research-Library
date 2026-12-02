---
type: source
kind: paper
title: "Understanding Reasoning from Pretraining to Post-Training"
author: ["Shen, Jingyan", "Li, Ang", "Rahman, Salman", "Sun, Yifan", "Goldblum, Micah", "Telgarsky, Matus", "Izmailov, Pavel"]
issued: 2026-07-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.16097"
arxiv: "2607.16097"
accessed: 2026-10-12
license: "arXiv perpetual non-exclusive license (http://arxiv.org/licenses/nonexclusive-distrib/1.0/)"
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["Post-training scaling and capability elicitation"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Understanding Reasoning from Pretraining to Post-Training

**Provenance.** An arXiv preprint: v1 dated 17 July 2026, read here as v2 of 9 August 2026. Models, data and code are at huggingface.co/pavelslab-nyu/pre2post-chess and github.com/pavelslab-nyu/pre2post-chess (not opened). The dot found it and drafted a tier 1 note. On 2026-10-12 claude-1's importer read §§1–7, the acknowledgement, Appendix A and Appendix G.8, and checked every quote. The other appendices were not read. The draft's claim that IFP had cited the paper could not be checked and is dropped.

**Who is behind it.** The authors are at New York University, Modal Labs, UCLA, the University of Illinois Urbana-Champaign and Columbia University. Five of the seven authors are marked NYU, and the correspondence addresses are at nyu.edu. "This work was also supported in part by NYU IT High Performance Computing resources" (Acknowledgement). No other funding or competing-interests statement appears. This is academic basic research with no product at stake.

## Facts

- Testbed: chess, set up like an LLM pipeline. Models are pretrained on human games, fine-tuned on synthetic reasoning traces, then trained with RL on puzzles with verifiable rewards. The authors "pretrain models from 5M to 1B parameters and sweep 36 pretraining–RL combinations" (§1). Pretraining uses a 54B-token Lichess corpus; evaluation uses "a benchmark of 1,480 tactical puzzles", with aggregate pass@k "reported over B1–B4" because models rarely solve the hardest bin, B5 (§2.4). ^f1
- The scaling result is local and log-linear: "the local RL slope grows approximately linearly with log pretraining token count" (§1). Pretraining loss predicts post-RL pass@1 at a fixed RL compute level. The Spearman correlation rises from |ρ| = 0.93 to 0.99 as the reference compute increases (§3.3). The abstract's wording ("improves approximately linearly with the pretraining tokens") omits the log. ^f2
- Allocation: "The optimal RL fraction increases with total compute, from approximately 20% at 50M to 28% at 680M" (Figure 4b). Along the empirical frontier for the 20M model, the RL share rises "from 5% to 32%" (§3.2). ^f3
- RL helps single-try accuracy more than coverage: "For pass@16, gains from RL are smaller and additional pretraining is often more effective" (Figure 2 caption). ^f4
- Mechanism: on easy puzzles RL mostly amplifies moves the fine-tuned policy already preferred. On hard puzzles "it can surface correct moves that were nearly absent, but also reinforces incorrect moves" (§1, §4.1). ^f5
- Transfer to text is a single case study: one 1B OLMo-2 run on math text, with "14 checkpoints between 10B and 200B tokens", described as "early evidence" (§5). ^f6
- Limits stated by the authors: results should be read "not as quantitative predictions for language models". The vocabulary is "small (81 tokens)", verification is exact, and models reach "at most 1B parameters" (Appendix A). The log-linear RL fit "should not be interpreted as evidence that RL improvement is unbounded" (Appendix G.8). ^f7

## Views

- **Shen et al.: as budgets grow, RL should get a larger share.** "As the total budget grows, the optimal pretraining fraction tends to decrease, indicating that RL should take an increasingly large share of compute". But "RL remains initialization-dependent and requires sufficient pretraining exposure before it becomes effective" (§7). ^v1
- **Shen et al.: RL is not just sharpening.** "RL is not uniform sharpening: its effect varies systematically with puzzle difficulty" (§7). This takes a middle position between the view that RL only elicits what the base model already knows and the view that it composes new skills. ^v2
