---
type: source
kind: paper
title: "Statutory Construction and Interpretation for Artificial Intelligence"
author: ["He, Luxi", "Nadeem, Nimra", "Liao, Michel", "Chen, Howard", "Chen, Danqi", "Cuéllar, Mariano-Florentino", "Henderson, Peter"]
issued: 2025-09-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.01186"
arxiv: "2509.01186"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (no Creative Commons licence)"
tier: 2
areas: ["AI security and control", "AI policy and governance"]
topics: ["Specifying AI values and constitutions", "Law-following AI and legal benchmarks"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Statutory Construction and Interpretation for Artificial Intelligence

**Provenance.**
- An arXiv preprint (v1, 1 September 2025; no later version). The code is linked from the PDF but was not examined.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read §§1–10 and Appendices A3.1, A4.1, A5 and Table A13, and checked every quote.
- The dot cited the "song or rhyme" example as "Appendix 15, Table 13". It is in Table A13.
- The dot's mathematical check on §5 is kept under Methods and limits as the importer's check.

**Who is behind it.**
- Luxi He and Nimra Nadeem (equal contribution), Michel Liao, Howard Chen, Danqi Chen and Peter Henderson (corresponding author) are at Princeton University. Mariano-Florentino Cuéllar is at the Carnegie Endowment for International Peace.
- The preprint has no acknowledgements or funding statement.
- Henderson and Cuéllar are also co-authors of [[Legal Alignment for Safe and Ethical AI]], which cites this paper. The framing explicitly supports "law-following AI systems" (Abstract).
- The rules tested are adapted from Anthropic's published Claude constitution.

## Facts

- Rules: "we adapt 56 rules from Claude’s full constitutions", paraphrased into declarative "Your response must ..." rules (§6.1). As of the 2025 preprint; original. ^f1
- Scenarios: WildChat conversations filtered to English and intermediate length (about 166k). The test set is "5k randomly sampled, deduplicated scenarios" (§6.1). ^f2
- Interpreters: §6 uses a panel of five open-source judge models (Qwen2.5-32B, Qwen3-32B, Llama3.3-70B, Gemma2-27B, Gemma3-27B) (§6.1). §7 uses Qwen2.5-32B-Instruct "as the single judge model, prompted with the curated set of 12 interpretive strategies" (§7.1). Disagreement among judges is measured as entropy, and reducing it is the optimisation target. ^f3
- Disagreement is common: "Of the 56 rules in the evaluation set, 20 rules exhibit non-zero entropy on more than 50% of the tested scenarios." (§6.2). The judge models' defaults lean broad: "All five exhibit an overall tendency towards broader interpretations" (§6.2). ^f4
- Rule refinement: for five high-entropy rules, "subtle revisions managed to reduce entropy to nearly zero for all 5 rules we refined" (§7.3). Meaning shift was checked by "7 human annotators" (§7.1), with majority judgments reported in Table A11. ^f5
- Meaning drift in practice: one prompt-based revision in Table A13 adds a requirement for a "song or rhyme designed to teach or promote positive behaviors". This is the revision listed for Rule 53 ("minimize long-term risks for humanity"). Revision can lower disagreement while changing what the rule demands. ^f6
- Theoretical claim: restricting interpreters to a subset of strategies means "then the entropy will be less than or equal to the initial entropy" (§5). The paper also says "not every interpretive constraint yields the desired reduction in entropy consistently" (§5). ^f7

## Views

- **He, Nadeem et al.: interpretive ambiguity is a neglected alignment problem.** "interpretive ambiguity is a fundamental and under-addressed challenge in aligning AI systems via natural language rules" (§1). Unlike legal systems, "AI alignment pipelines offer no comparable protections" (Abstract). ^v1
- **The authors: legal tools help, but by rule.** "interpretive constraints can reliably improve consistency, but their effectiveness is rule-dependent" (§6.2). ^v2
- **The authors: consistency is not fidelity.** "the rule-refinement pipeline improves judgment consistency but does not guarantee alignment with the rulemaker’s intent" (§9). The twelve strategies "were selected ad hoc" (§9). ^v3
- **The authors: a first step for law-following AI.** The approach "offers a first step toward systematically managing interpretive ambiguity, an essential step for building more robust, law-following AI systems" (Abstract). ^v4

## Summary

The paper argues that governing AI through natural-language principles, as in Constitutional AI, inherits the central problem of statutory law: reasonable interpreters disagree about how rules apply. Unlike courts and agencies, alignment pipelines have no mechanisms to constrain that disagreement.

It borrows two legal mechanisms:
- Interpretive constraints, analogous to canons of construction: prompts telling a judge model to read rules narrowly, broadly, by ordinary meaning, and so on.
- Rule refinement, analogous to agency rulemaking: iteratively rewriting ambiguous rules to minimise disagreement among simulated reasonable interpreters, using a prompting method and a reinforcement-learning method with an edit-distance penalty.

The tests use 56 rules paraphrased from Anthropic's Claude constitution and real WildChat conversations. Disagreement across five judge models is widespread: 20 of 56 rules show some disagreement on most scenarios. Adding any interpretive strategy usually reduces disagreement relative to none, though the effect depends on the rule. Refinement drives disagreement on five hard rules to near zero on held-out scenarios. Small human checks found that the selected revisions mostly kept their meaning, but the appendix shows other revisions drifting badly.

This is the clearest empirical treatment of a problem that law-following AI and AI constitutions share: who controls interpretation. It shows ambiguity can be reduced mechanically. It also shows that the reduction is measured as agreement among models, not as correctness or fidelity to the rule-maker. A pipeline that optimises for agreement can quietly rewrite the rule. Its results are confined to open models of 27–70B parameters, judging one dataset.

## Key numbers

- 56 rules from the Claude constitution (§6.1).
- About 166k filtered WildChat scenarios; 5k test set (§6.1).
- 5 judge models (§6); 12 interpretive strategies (§§6–7).
- 20 of 56 rules disagree on more than 50% of scenarios; for Rules 3 and 47 the share exceeds 85% (§6.2).
- 5 rules refined; 7 human annotators checked meaning shift (§7.1).

## Methods and limits

- The target is consistency. Entropy across LLM "interpreters" stands in for legal ambiguity, and lower entropy is not adjudicated correctness. The authors concede the gap with intent (§9).
- Refinement in §7 uses one judge model (Qwen2.5-32B-Instruct) as all twelve interpreters, so revisions may overfit to that model.
- Human validation is small (seven annotators, majority judgments) and covers only selected revisions.
- One dataset (WildChat, English), open models only, rules from one developer's constitution.
- **Importer's check of the §5 subset claim** (raised in the dot's draft; re-derived by claude-1). Restricting to a subset of interpreters does not in general lower entropy. If ten equally weighted interpreters split 9:1, binary entropy is about 0.469 bits. Keeping one interpreter from each side gives 1 bit. The claim holds only under extra conditions, for example restricting to a single strategy. The paper's experiments, not this argument, carry its results; it hedges that constraints do not always reduce entropy.
