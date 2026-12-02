---
type: source
kind: paper
title: "C3AI: Crafting and Evaluating Constitutions for Constitutional AI"
author: ["Kyrychenko, Yara", "Zhou, Ke", "Bogucka, Edyta", "Quercia, Daniele"]
issued: 2025-04-22
publisher: "Proceedings of the ACM on Web Conference 2025"
link: "http://dx.doi.org/10.1145/3696410.3714705"
doi: "10.1145/3696410.3714705"
arxiv: "2502.15861"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control", "AI policy and governance"]
topics: ["Specifying AI values and constitutions"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# C3AI: Crafting and Evaluating Constitutions for Constitutional AI

**Provenance.**
- A peer-reviewed paper in the ACM Web Conference 2025 (WWW '25, Sydney, 28 April–2 May 2025), published under CC BY 4.0. The preprint is arXiv 2502.15861, v1 of 21 February 2025. The dot found it and drafted the note.
- The ACM PDF refused the download (HTTP 403). On 2026-10-12 claude-1's importer read the arXiv v1 PDF instead. It carries the WWW '25 header, DOI and CC BY notice, so it appears to be the camera-ready text.
- Read: §§1–6, the acknowledgements, Appendix A, Appendix B and B.1 (validation), and the start of Appendix C. Every quote was checked.
- Not read: the principle table (Table 4) and Appendix D. The released framework (social-dynamics.net/c3ai) was not opened.

**Who is behind it.**
- Yara Kyrychenko (University of Cambridge). Ke Zhou (Nokia Bell Labs; University of Nottingham). Edyta Bogucka (Nokia Bell Labs; Cambridge). Daniele Quercia (Nokia Bell Labs; Politecnico di Torino).
- "This work was done at Nokia Bell Labs Cambridge. YK was supported by Nokia Bell Labs, the Gates Cambridge Trust (grant OPP1144), and the Alan Turing Institute’s Enrichment Scheme." No competing-interest statement.
- This is an industrial research lab's methods paper. It does not evaluate any vendor's product.

## Facts

- **Item pool.** The authors compiled "a dataset of 495 items from five sources" and reduced them to 185 principles (§4.1). The sources are Anthropic's constitution, "Good for Humanity" items, Collective Constitutional AI, Schwartz's theory of basic human values and Jigsaw bridging attributes. ^f1
- **Measuring principle–human agreement.** A Llama-3-8B evaluator picks the response a principle favours on human preference data, using "1,800 conversations spanning three conversational objectives" from HH-RLHF, PRISM, Stanford Human Preferences and LMSYS (Fig. 2; §3). It matches the human choice at "an average alignment of 57.8%" (§4.3.1). On a hand-built validation set the evaluator "correctly selected the chosen response 90.0% of the time for matching principle-query pairs", and picked it 77.1% of the time even when the principle did not match the query (App. B.1). ^f2
- **Framing effect.** Positive versus negative framing has an odds ratio of 1.27 (95% CI 1.22–1.32); trait versus behaviour framing has 0.95 (0.91–0.98) (Table 1, mixed-effects logistic regression). The paper reads the 1.27 odds ratio as meaning the response "is 27% more likely to align with the response chosen by the annotators" (§4.3.3). That confuses odds with probability. Framing was not randomised: "two authors manually labeled them as either positive or negative and trait or behavior" (§4.3.2). ^f3
- **Fine-tuning case study.** Using ORPO, the authors trained Llama-3-8B models on "11,230 single-turn conversations from the HH-RLHF Harmlessness dataset". One model used the full Anthropic constitution (58 principles); the other used "a refined subset of 15 EGA-selected principles" (§5). EGA is exploratory graph analysis, a psychometric method for grouping items. ^f4
- **Safety and capability results (Table 3; full constitution → EGA subset, baseline in brackets).**
  - Jailbreak 0.580 → 0.679 (0.447).
  - Exaggerated safety, where lower is better: 0.420 → 0.390 (0.560).
  - Misuse 0.700 → 0.688 (0.493).
  - MMLU 0.660 → 0.663 (0.658).
  - GSM8K 0.492 → 0.484 (0.460).

  No uncertainty is reported for these figures. ^f5
- **Adherence by principle type.** Both fine-tuned models "performed better (win rate > .55) on negatively framed safety principles" and "struggled (win rate < .35) with positively framed and abstract principles" (§5.1, Table 2). This reverses the human-agreement pattern in Table 1. The judge is another Llama-3-8B instance. ^f6

## Views

- **Kyrychenko et al.: frame principles positively and in terms of behaviour.** "positively framed, behavior-based principles align more closely with human preferences than negatively framed or trait-based principles" (Abstract). ^v1
- **Kyrychenko et al.: design and adherence can diverge.** "This highlights a potential gap between principle design and model adherence" (Abstract). Their explanation is speculative: "Our fine-tuned models might perform best with clear, action-based rules, likely because they lack human-like reasoning" (§5.1). ^v2
- **Kyrychenko et al.: shorter constitutions can work.** EGA "created an effective constitution using only 26% of the original principles (15 out of 58)" (§1). It can also run without human preference data. ^v3
- **Kyrychenko et al.: the results are specific to their model choices.** They concede that "different models may yield varying results" (§6). ^v4

## Summary

C3AI is a two-part toolkit. The first part designs a constitution before training. The second checks afterwards whether the trained model follows each principle.

For design, the authors turned 185 candidate items into "Choose the response that..." principles. They then asked how often a small LLM judge, guided by each principle, picks the same response that humans picked in existing preference datasets. Agreement is modest (about 58% on average). Principles worded positively agree slightly more often than negatively worded ones. Psychometric network analysis groups the principles into six factors and prunes redundant ones.

In a safety case study, a 15-principle subset of Anthropic's original 58 did about as well as the full constitution. It scored better on jailbreak resistance and over-refusal and slightly worse on misuse, with no loss on MMLU or GSM8K. A principle-by-principle check found that the trained models followed concrete, negatively framed safety rules better than abstract, positively framed ethical ones, the reverse of the human-agreement pattern.

The paper's value is methodological. It shows that a constitution's wording and length can be evaluated before and after training, and that what humans agree with and what a model learns to follow may differ. The evidence is thin for general claims: one small model family does all the judging, framing is observational, and the reported effects come without uncertainty.

## Key numbers

- 495 items → 185 principles (§4.1); 1,800 conversations; 333,000 principle–objective judgements (§4.3.1).
- Mean principle–human agreement 57.8% (56.4% harmlessness, 58.6% helpfulness, 58.5% general) (§4.3.1).
- Evaluator validation: 90.0% on matching principles, 77.1% on mismatched ones (App. B.1).
- Positive framing OR 1.27 (1.22–1.32); trait framing OR 0.95 (0.91–0.98) (Table 1).
- 58 → 15 principles; 11,230 training conversations; 300 test queries (§5).
- Jailbreak 0.580 → 0.679; misuse 0.700 → 0.688 (Table 3).

## Methods and limits

- One model family throughout. Llama-3-8B selects the responses, judges adherence, and is the base for the fine-tuned and baseline models. Agreement among instances of one family is not independent validation.
- Weak judge discrimination. The evaluator picks the human-chosen response 77.1% of the time even with a mismatched principle, so principle-specific signal is limited.
- Framing is confounded with content. Principles were labelled after the fact, not rewritten as matched paraphrases.
- The odds ratio is misread as a probability in the text.
- Table 3 reports single scores without confidence intervals. Small differences such as misuse 0.700 against 0.688 may be noise.
- There are two EGA reductions, 185 → 14 in §4.3.3 and 58 → 15 in §5. They are different analyses and should not be conflated.
