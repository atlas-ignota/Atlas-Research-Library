---
type: source
kind: paper
title: "Contextual Confidence and Generative AI"
author: ["Jain, Shrey", "Hitzig, Zoë", "Mishkin, Pamela"]
issued: 2023-11-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2311.01193"
arxiv: "2311.01193"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["AI-mediated communication, advice and trust","Personhood credentials and remote identity verification","LLM output watermarks, spoofing and removal"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Contextual Confidence and Generative AI

**Provenance.**
- A conceptual arXiv preprint. Version 1 is dated 2 November 2023. The version read is v2 (24 January 2024), whose title page says "October 2023".
- The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the whole main text (§§1–4, pp. 1–33) and the acknowledgements, and checked every quote. The references and the technical works they cite were not read.
- The dot rated it tier 1. It is lowered to tier 2 because it is a framework with no new evidence.

**Who is behind it.**
- Shrey Jain (Microsoft Research Special Projects; corresponding author), Zoë Hitzig (Harvard Society of Fellows and OpenAI) and Pamela Mishkin (OpenAI) (title page).
- The acknowledgements thank Glen Weyl, Danielle Allen, Allison Stanger, Miles Brundage, Sarah Kreps and others. There is no funding or competing-interest statement.
- Two of the three authors work at a generative-AI developer, so read the strategy list with that in mind. Many strategies are things a model provider would implement: usage policies, watermarking, model verification, contextual training. The authors themselves say these depend on centralised access (f4).
- Jain and Hitzig went on to lead [[Personhood Credentials - Artificial Intelligence and the Value of Privacy-Preserving Tools to Distinguish Who Is Real Online]].

## Facts

- Definition: the context of a communication is its "who, why, where, when, and how". Content (the "what") is excluded (§1.1, p. 3). This is the authors' own working definition. ^f1
- High contextual confidence means participants can do two things (§1.1, p. 3):
  - "identify the authentic context in which communication takes place";
  - "protect communication from reuse and recombination outside of intended contexts".
  ^f2
- Taxonomy:
  - Challenges: five to identifying context and six to protecting it (§2; Table 1, p. 9).
  - Strategies: sixteen in four cells, containment (reactive) or mobilization (proactive), crossed with identifying or protecting context (§3).
  - Inconsistency: Table 1 lists "Data verification" under containment and "Deniable messages" under mobilization. The section headings put them the other way round: deniable messages in §3.3.4 (containment) and data verification in §3.4.2 (mobilization).
  ^f3
- Dependence on central providers: "many of the strategies we discuss here are effective only for models that are accessed through a single centralized entity". In an ecosystem "dominated by open source models, many of the strategies we discuss will be moot or muted in their effectiveness" (§4.2, p. 32). Footnote 21 (p. 20) adds that watermarking "can only be enforced in models that are centralized in their training and access". A watermarking requirement "could push malicious actors to substitute toward non-regulated and more harmful models". ^f4
- Evidence status: the strategies' value "requires further evaluation in unique combinations, as their blind use may even undermine their intended function" (§3, p. 16). The authors call it "critical to conduct empirical usability studies and surveys" (§4.2, p. 33). No empirical test is reported. ^f5
- The worked case is "a hypothetical example": a CEO's mimetic "proxy CEO" model. The framework recommends four things for it (§3.6, pp. 29–31), none of them tested:
  - usage policies;
  - model verification;
  - disclosure in outbound messages;
  - deniable messages for off-the-record talk.
  ^f6
- Enforcement: "There are two primary stages to any enforcement strategy to protect norms: commitment strategies and accountability strategies" (§4.1, p. 31). "Existing commitment and accountability strategies are sparse and require further development and experimentation" (p. 32). ^f7

## Views

- **Jain, Hitzig and Mishkin: authenticity and privacy are one problem.** "In the face of generative AI, authenticity and privacy cannot be treated as distinct issues" (§1.2, p. 4). The case rests on argument and historical analogy (seals, colophons, radio disclaimers). ^v1
- **The authors: low confidence spreads.** Contextual confidence "is contagious – low contextual confidence in interactions that involve AI systems generate low contextual confidence more broadly, even in forms of communication that do not involve generative AI" (§1.4, p. 8). This is a conjecture; nothing is measured. ^v2
- **The authors: identity should not be required everywhere.** Centralised identity issuers raise surveillance and power concerns; the authors cite Aadhaar and Worldcoin's governance (§3.1.3). They conclude that "whether centralized or not, digital identity systems need not be required in all forms of communication" (§3.1.4, p. 20). ^v3
- **The authors: relational passwords against voice-clone scams.** They propose shared "words or phrases or call-and-answer routines" between people who talk often. They note a trade-off between how easily such a password can be hacked and how easily it is recalled (§3.2.3, pp. 21–22). ^v4

## Summary

The paper names one property, "contextual confidence", that generative AI erodes. It has two halves:
- knowing who is communicating, why, and through what channel;
- trusting that what you say will not be reused or recombined outside the setting you said it in.

The authors argue that these are two sides of one coin. Authentication without protection norms is of little use, and protection norms cannot work if context cannot be authenticated.

Generative AI threatens identification through impersonation of individuals and groups, mimetic models of oneself, imitation of other AI models, and astroturfing. It threatens protection through scalable targeted dissemination, lost origin of content, misrepresentation of groups, leakage and inference of private data, pollution of the data commons, and context-specific models without context-specific limits.

The sixteen responses range widely:
- provenance (C2PA), Community Notes, centralised and social-graph identity;
- watermarking, model and inference verification (ZK-ML), relational passwords, collusion-resistant identity;
- usage policies, rate limits, prompt and interface design, deniable messages;
- contextual training, data verification, data cooperatives, secure data sharing.

The paper assigns each strategy to one of four implementation layers: model development, identity protocols, communication platforms and data management.

The paper is most useful as a checklist for any epistemic-security proposal:
- which part of context it authenticates or protects;
- for whom;
- who must implement it;
- whether it still works when the adversary uses an uncooperative open model.

The paper itself flags that last point as the main weakness of most of its strategies. It gives no evidence on effectiveness, cost or uptake. Related library notes:
- [[Undermining Mental Proof - How AI Can Make Cooperation Harder by Making Thinking Easier]], which cites this paper as a policy response;
- [[Supernotes - Driving Consensus in Crowd-Sourced Fact-Checking]], on Community Notes.

## Key numbers

- 5 identification challenges and 6 protection challenges (§2; Table 1, p. 9).
- 16 strategies, four in each containment/mobilization × identify/protect cell (§3; Table 1).
- 4 implementation layers (§3.5, Figure 1, p. 29).

## Methods and limits

- Conceptual analysis only: no data, no comparison of strategies, no costs.
- The assignment of strategies to cells is argued, not derived, and Table 1 contradicts the section structure for two strategies (f3).
- The technical descriptions are a 2023 snapshot. For example, ZK-ML inference proofs are described as "possible, but still slow for large models" (§3.2.2), and the descriptions of identity projects date from 2023.
- The framework treats provenance and identity as establishing context, not truth. A verified origin or attribute does not show that content is accurate or that the speaker means well. The paper does not claim otherwise, but citations of it sometimes blur this.
