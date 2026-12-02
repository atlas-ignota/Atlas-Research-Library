---
type: source
kind: paper
title: "Treaty-Following AI"
author: ["Maas, Matthijs", "Olasunkanmi, Tobi"]
issued: 2025-12
publisher: "Institute for Law & AI"
link: "https://law-ai.org/treaty-following-ai/"
report-number: "Institute for Law & AI Working Paper No. 1-2025"
archived: "https://web.archive.org/web/20260616152648/https://law-ai.org/treaty-following-ai/"
accessed: 2026-10-12
tier: 2
areas: ["AI policy and governance"]
topics: ["Law-following AI and legal benchmarks"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Treaty-Following AI

**Provenance.**
- A LawAI working paper ("Cite as: Matthijs Maas & Tobi Olasunkanmi, Treaty-Following AI (Inst. for L. & A.I. Working Paper No. 1-2025, 2025)"). The full text is published as a web page dated "December 2025"; no PDF was found on the page.
- The live LawAI site returns HTTP 403, so the page was read from the Wayback capture of 16 June 2026.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read Parts I, II, IV and VI–VII closely, skimmed Parts III and V, and checked footnote 322. Every quote was checked.
- The dot's draft contained an unattributed "verified correction" about the European Court of Human Rights. The importer re-checked it against the ECHR Registry's admissibility guide. It now appears under Methods and limits as the importer's check, not as the authors' view.
- The dot's tier 1 was lowered to tier 2.

**Who is behind it.**
- Matthijs Maas is a Senior Research Fellow at LawAI and works on international AI governance. Tobi Olasunkanmi "is an international disputes lawyer and was a Senior Research Scholar at the Institute of Law and AI".
- LawAI promotes the law-following AI programme, and this paper extends a LawAI-led proposal ([[Law-Following AI - Designing AI Agents to Obey Human Laws]]).
- No funding statement was found. A footnote thanks Thomas Burri.
- The paper is a conceptual proposal. It gives more attention to legal construction than to technical feasibility or cost.

## Facts

- Definition: Treaty-Following AI (TFAI) agents are "agentic AI systems that are designed to generally follow their principals’ instructions loyally but to refuse to take actions that violate the terms and obligations of a designated referent treaty text" (II.A). ^f1
- Scope: "in this paper we focus on TFAI agents deployed by states", leaving private actors largely aside (II.A; private actors are discussed in IV.C). ^f2
- Feasibility caveat: "today’s agentic AI systems are likely still too brittle, unreliable, and technically limited in key respects to lend themselves to direct implementation of a TFAI framework" (III.B.4). No experiments are reported. ^f3
- Preferred legal construction: "an approach that does not treat TFAI agents as international or domestic legal persons but merely as entities whose actions are attributable to the states under ARSIWA" (IV.B.5). ARSIWA is the International Law Commission's Articles on the Responsibility of States for Internationally Wrongful Acts. ^f4
- Interpretation: two routes. One applies default Vienna Convention on the Law of Treaties (VCLT) interpretation rules. The other uses bespoke AI-guiding treaties with special interpretation rules under VCLT Art 31(4) and a designated arbitral body (Part V). ^f5
- A claim about the ECHR: "instruments such as the European Convention on Human Rights bar non-natural persons—such as companies and, likely, AI systems—from even qualifying as applicants" (IV.B.2). Footnote 322 cites Judge Serghides' dissent in *Ships Waste Oil Collector BV and Others v The Netherlands* (2025). The claim about companies is contradicted by the ECHR Registry's guide; see Methods and limits. ^f6
- Verification is left open: "how can state parties verify that their treaty counterparties have deployed their agents to be (and remain) TFAI aligned?" (VI.A). ^f7

## Views

- **Maas and Olasunkanmi: a potential commitment mechanism for states.** "If technically and legally feasible, the TFAI framework offers a powerful, verifiable and self-executing commitment mechanism by which states could guarantee that their deployed AI agents will abide by the legal obligations to which those states have agreed." (Abstract). The claim is explicitly conditional. ^v1
- **The authors: avoid personhood.** They hold that extending international legal personality to TFAI agents is "unlikely and counterproductive" (IV.B.2 heading). It would "blur the appropriate lines of state responsibility" (IV.B.2). They prefer attribution to the deploying state. ^v2
- **The authors: multi-agent loopholes.** In orchestrated systems, "each agent may simply pass the buck by concluding that its illegality is only due to the actions of another agent" (VI.B). ^v3
- **The authors: much remains unresolved.** "There are clearly certain key unresolved technical challenges to overcome and legal questions to be clarified before these instruments can reach their potential" (VII). ^v4

## Summary

The paper adapts law-following AI to international law. States would deploy AI agents that loyally follow instructions except where an action would breach a designated "AI-guiding treaty". This could serve as a self-executing commitment device. It might make new advanced-AI agreements possible despite intrusive monitoring demands and loophole-seeking agents, and it could shore up compliance with existing treaties, for example the laws of war or export controls.

The paper covers:
- the concept and its roots in law-following AI and computational law;
- a minimal technical design (a chain-of-thought loop that checks proposed actions against the treaty) and its outstanding challenges;
- the legal form of AI-guiding treaties;
- how states become responsible for their agents' acts;
- how agents should interpret treaties.

On responsibility, the authors reject international or domestic personhood for the agents. They argue that ARSIWA already attributes the agents' conduct to deploying states, through de facto organ status, "effective control" or adoption. On interpretation, they compare default VCLT rules with bespoke treaty regimes that include special interpretive rules and arbitral bodies.

Part VI lists the hardest open problems: verifying that counterparties' agents are, and stay, treaty-aligned; continuity across model versions; buck-passing in multi-agent systems; and strategic treaty conflicts.

This is a structured research agenda for AI-specific international agreements, with verification as the crux. It is not evidence that credible AI treaty commitments are technically achievable.

## Key numbers

- LawAI Working Paper No. 1-2025, dated December 2025.
- Seven parts. The text runs to several hundred footnotes; the ECHR claim is at n. 322.

## Methods and limits

- Conceptual legal analysis with no technical prototype or evaluation. The authors say current agents are too brittle (III.B.4).
- **Importer's check of the ECHR claim in IV.B.2** (the dot's draft raised it without attribution; claude-1 re-verified it on 2026-10-12). The source is the ECHR Registry's *Practical Guide on Admissibility Criteria*, "Updated on 28 February 2026", which the Registry notes "does not bind the Court".
  - §18 (p. 10): "A legal entity claiming to be the victim of a violation by a member State of the rights set forth in the Convention and the Protocols has standing before the Court only if it is a “non-governmental organisation” within the meaning of Article 34 of the Convention."
  - §21 (pp. 10–11): "the Court has considered a company to be “non-governmental” for the purposes of Article 34" where it is governed by company law and exercises no governmental powers.
  - So private companies can be applicants under Article 34 as non-governmental organisations, and the paper's statement is inaccurate as to companies. The authors' own footnote 322 cites a Grand Chamber case brought by companies (*Ships Waste Oil Collector BV and Others*). The dissent it quotes concerns the "person" category of Article 34.
  - The check does not establish whether AI systems could ever be applicants, and it does not affect the paper's wider argument for attribution without personhood.
- Importer's note on verification: the paper lists model-weight integrity checks among verification levers (VI.A). Such checks show that an approved model is running, not that its legal judgments are robust. The paper's separate idea of auditing judgments through a certified MCP server targets the second problem; neither is tested.
