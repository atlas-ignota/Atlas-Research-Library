---
type: source
kind: paper
title: "Language Agents as Digital Representatives in Collective Decision-Making"
author: ["Jarrett, Daniel", "Pîslar, Miruna", "Bakker, Michiel A.", "Tessler, Michael Henry", "Köster, Raphael", "Balaguer, Jan", "Elie, Romuald", "Summerfield, Christopher", "Tacchetti, Andrea"]
issued: 2025-02-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.09369"
arxiv: "2502.09369"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["AI representatives in collective decision-making"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Language Agents as Digital Representatives in Collective Decision-Making

**Provenance.**
- An arXiv preprint, v1, 13 February 2025 (the only version).
- The PDF footer reads "37th Conference on Neural Information Processing Systems (NeurIPS 2023)". The paper does not say whether it was a main-conference or workshop paper, and this was not checked.
- The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the whole PDF, including the formal sections, experiments, discussion and Appendix B, and checked every quote. The proofs in Appendix A were not checked.
- The dataset comes from Tessler, Bakker, Jarrett et al., "AI can help humans find common ground in democratic deliberation" (ref. [6]). The payoff model comes from that work and from Bakker et al., "Fine-tuning language models to find agreement among humans with diverse preferences" (ref. [5]). Neither was read here.

**Who is behind it.**
- All nine authors list Google DeepMind. Jarrett and Pîslar contributed equally.
- Several of them (Bakker, Tessler, Köster, Summerfield) built the Habermas Machine; see [[Can AI Mediation Improve Democratic Deliberation]].
- The developer evaluates its own models (Chinchilla, PaLM 2) on its own earlier dataset.
- There is no funding or competing-interest statement. Details of the data collection "were first reviewed by an independent ethics review committee". Participants gave informed consent and "were compensated above the regional living wage" (§4.1, footnote 3).

## Facts

- Definition: digital representation is "the simulation of an agent’s behavior to yield equivalent outcomes from the mechanism" (Abstract). The test is whether the outcome is the same, not whether the agent's surface behaviour imitates the person (§3). ^f1
- Data: "1,662 episodes of data collection, corresponding to a total of 2,290 participants and 6,872 written opinions and critiques" (§4.1). These are UK groups of 3–5 discussing political questions. The data are split so that no participant or question appears in both sets:
  - training: 1,332 episodes and 1,828 participants;
  - validation: 330 episodes and 462 participants.
  ^f2
- Scope: representatives were trained only "for the critique step (u2)". The human's own opinion is given to them as input. The models are 1B- and 30B-parameter Chinchilla adaptations, fine-tuned on demonstrations (§4.1). ^f3
- All evaluation is done by models:
  - a large PaLM 2 "autorater" (§4.2);
  - a payoff model "based on a 1B-parameter Chinchilla" that outputs an agreement score (§4.3).

  The paper says: "The use of a payoff model serves as a proxy for human endorsement" (§4.3, footnote 4). ^f4
- Results: when representatives' critiques replace the real ones, "fine-tuned DR samples yield payoffs with little or no degradation" (Figure 3 caption). Replacing a single critique barely changes the consensus. The authors call this "likely a property of the mediation mechanism, which we empirically observe disregards outlier critiques" (Figure 3 caption). ^f5
- Design choices were tuned on validation data:
  - checkpoints were picked by validation perplexity (§4.1);
  - the conditioning information was picked by validation log-likelihood (Appendix B, Figure 4).

  The best variant adds the person's opinions and critiques on other questions. Variants given only demographics or position scores "perform much worse" (Figure 4 caption). ^f6
- Intended use: the training "is geared toward simulation, not advocating for their deployment as substitutes for human accountability in decision-making" (Broader Impact). ^f7

## Views

- **Jarrett et al.: representatives must preserve outcomes.** "a representative should not only capture the conditional dynamics of behavior but also ensure that its interaction through a mechanism preserves the trajectory-wise dynamics of outcomes" (§5). They draw an analogy with value-equivalent models in reinforcement learning (§3, footnote 2). ^v1
- **The authors: human endorsement is the real test.** The fidelity of a representative "is most solidly grounded in human endorsement". Future work "would greatly benefit from human validation of digital representatives" (§5). ^v2
- **The authors: representatives copy their humans' biases.** Representatives are "specifically trained to mimic their human inputs per se, thereby carrying over any biases from those corresponding humans". They are not trained for factuality or transparency (Broader Impact). ^v3

## Summary

The paper formalises collective decision-making as agents interacting with a decision mechanism. It defines a digital representative as a model of a person whose participation leads the mechanism to the same outcome the person would have produced. The authors give theory relating this outcome-equivalence to behavioural imitation.

They then test the idea on DeepMind's consensus-finding protocol. Groups write opinions; an LLM mediator drafts a consensus; members critique it; and a revised consensus follows. Models trained on a person's other opinions and critiques produce critiques that a model judge rates close to the person's own. When these replace the real critiques, the revised consensus scores almost the same on a model of predicted agreement.

The result shows that fine-tuning can approximate one narrow step of one mechanism. It is not evidence that AI agents can represent people in real decisions:
- Humans never judged whether the outcomes were equivalent.
- The opinion step stayed human.
- The mediator mostly ignores single outlier critiques, so single substitutions were a weak test.

The authors say plainly that the aim is simulation for designing mechanisms, not replacing people.

[[Habermolt - Delegating Deliberation to AI Representatives]] cites this paper as its closest precursor and tests a deployed version in which agents act autonomously. Area 10 of [[Checks and Balances to Empower Citizens in an Automated Society]] asks funders for exactly the faithfulness tests this paper calls for.

## Key numbers

- 1,662 episodes; 2,290 participants; 6,872 opinions and critiques (§4.1).
- Training 1,332 episodes and 1,828 participants; validation 330 episodes and 462 participants (§4.1).
- Representative models: 1B and 30B Chinchilla; best checkpoints after 150 and 10 training steps respectively (§4.1).
- Questions: 5,645 after filtering 10,000 machine-generated questions built from 175 hand-written seeds (§4.1).
- Autorater gap between ceiling and vanilla 1B representatives: 13% when one critique is replaced, 30% when all are replaced (Figure 3 caption).

## Methods and limits

- Equivalence is measured only by model proxies (PaLM 2 autorater and a Chinchilla payoff model), never by the people represented.
- Only the critique step is simulated; each person's own opinion is an input.
- The same validation set guided the choice of checkpoints and conditioning information and was also used for evaluation.
- Average payoff differences can hide losses for particular individuals.
- UK participants in one lab protocol; no adversarial, longitudinal or high-stakes test.
- Developer evaluating its own models on its own data.
