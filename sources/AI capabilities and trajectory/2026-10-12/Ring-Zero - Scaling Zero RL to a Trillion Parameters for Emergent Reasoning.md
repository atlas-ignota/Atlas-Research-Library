---
type: source
kind: paper
title: "Ring-Zero: Scaling Zero RL to a Trillion Parameters for Emergent Reasoning"
author: ["Tang, Xinyu", "Cao, Qianggang", "Liu, Yurou", "Zhan, Yuliang", "Lan, Xiaochong", "Li, Yifan", "Yan, Yuchen", "Peng, Han", "Dong, Zican", "Zhang, Zhenduo", "Wang, Tianshu", "Kong, Xinyu", "Wen, Zujie", "Zhao, Wayne Xin", "Zhang, Zhiqiang", "Zhou, Jun"]
issued: 2026-07-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.12395"
arxiv: "2607.12395"
accessed: 2026-10-12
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

# Ring-Zero: Scaling Zero RL to a Trillion Parameters for Emergent Reasoning

**Provenance.** An arXiv preprint (v1, 14 July 2026). The importer read v2, dated 16 July 2026. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read §§1–5, the opening of §6, §7 and §8, and Table 1, and checked every quote. The case examples in §6 and the appendices, including the judge prompts in Appendix B, were only skimmed.

**Who is behind it.**
- Sixteen authors from the Gaoling School of AI at Renmin University of China, Ant Group, Tsinghua University and Zhejiang University. The corresponding authors are Wayne Xin Zhao (Renmin) and Zhiqiang Zhang (Ant Group).
- The authors train and report on their own model family (Ring-2.5, built on Ling-2.5 base models), so this is a developer evaluating its own models. No funding or competing-interest statement was found.
- The prose is strongly promotional ("a profound validation", "This proves").

## Facts

- Two base models are compared (§4.1):
  - "Ling-2.5-1T-Base, a 1-Trillion parameter Mixture-of-Experts (MoE) model with 63B activated parameters";
  - "Ling-2.5-flash-Base, a 104B parameter MoE model with 7.4B activated parameters".
  - Training ran on "320 × H200 GPUs". ^f1
- "Zero RL" here includes supervised fine-tuning on the model's own outputs. After first-stage RL, "we curate and filter high-quality responses from the first stage RL expert model. We then fine-tune the base model for 3 epochs" (§4.1). ^f2
- Not every reward is rule-checked. In later stages the correctness reward comes from "an LLM-as-a-Judge evaluator (i.e., Qwen3-Next-80B-A3B-Instruct)" (§4.1). ^f3
- Results (Table 1, pass@1 averaged over 64 runs): first-stage RL reached "84.2% accuracy on AIME 2026" (§4.2). After the second RL stage the AIME 2026 score is 92.5. ^f4
- Readability is judged by a model, not by people. "Across all 90 AIME problems (2024 to 2026)", traces were compared with four baselines using an LLM-as-a-Judge (§4.3.1). The paper then states: "This confirms that the emergent structured reasoning reflects a genuinely superior logical organization that human readers find easier to understand and follow" (§4.3.1). No human study is reported. ^f5
- Scale comparison: "After 3,600 steps, Ring-2.5-1T-Zero-I achieves 89.06% on AIME 2024 and 83.28% on AIME 2025. In contrast, Ring-2.5-flash-Zero only reaches 71.72% and 63.54% even after 5,200 steps" (§5.1). For the 104B model, "we found it necessary to introduce a hand-designed reward to successfully guide the model toward structured formatting and self-verification" (§6). ^f6

## Views

- **Tang et al.: scale is a prerequisite for zero RL.** "These results confirm that massive parameter capacity is a fundamental prerequisite for effective zero RL" (§5.1). The claim rests on two models from one family. ^v1
- **The authors: RL first discovers, then sharpens.** "pass@1024 increases during the initial phase of training but eventually plateaus", while pass@1 keeps rising. They read this as an early "discovery" phase followed by "sharpening" (§5.2). ^v2
- **The authors: pretraining caps what RL can do.** "If specific mathematical concepts or proof techniques are absent from the pretraining data, RL cannot magically invent them" (§5.6). ^v3
