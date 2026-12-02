---
type: source
kind: paper
title: "Beyond Preferences: Learning Alignment Principles Grounded in Human Reasons and Values"
author: ["Bell, Henry", "Schertel, Lara Neubauer da Costa", "Ding, Bochu", "Fain, Brandon"]
issued: 2026-01-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.18760"
arxiv: "2601.18760"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing); the PDF carries a conflicting ACM template notice, see Provenance"
tier: 3
areas: ["AI policy and governance", "AI security and control"]
topics: ["Specifying AI values and constitutions"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Beyond Preferences: Learning Alignment Principles Grounded in Human Reasons and Values

**Provenance.**
- An arXiv preprint, v1 of 26 January 2026, marked "Manuscript submitted to ACM". The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the main text (§§1–8), the limitations, Appendix A (the two constitutions) and Appendix B (alignment procedure), and checked every quote. The survey materials and the remaining appendices were not read.
- The arXiv listing gives CC BY 4.0. The PDF, however, carries the ACM template notice: "To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission and/or a fee." `full-text` is therefore set to unavailable until someone decides which applies.
- The Fig. 2 caption labels the GCAI constitution "Constitution generated with SACAI", apparently a leftover name.

**Who is behind it.**
- Four Duke University authors: Henry Bell, Lara Neubauer da Costa Schertel, Bochu Ding and Brandon Fain. No funding or competing-interest statement was found. An IRB approved the surveys.
- The authors developed the method (GCAI) and compare it with their own replication of a baseline (Inverse Constitutional AI, ICAI).
- A generative-AI usage statement says no manuscript text was AI-generated.

## Facts

- **The two constitutions draw on different data.** GCAI takes "contextual" principles from human-written reasons in HelpSteer2 and "general" principles from PRISM survey answers, five of each, for a 10-principle constitution (§4.4). The authors note: "The ICAI principles are all contextual, learned from preference annotations in the Helpsteer 2 Dataset [41], whereas the GCAI constitution includes general principles learned from survey data of AI alignment values in the PRISM dataset [25]" (§6.5). So the comparison changes the data source as well as the algorithm. See [[The PRISM Alignment Dataset]]. ^f1
- **Whole-constitution survey.** "101 participants were recruited through the Prolific platform". Of these, "51 participants completed the constitution-level survey" (§5.3). In that group, 41 preferred GCAI personally and 10 preferred ICAI; for governing AI for the US population the split was 40 to 10 with 1 tie; on moral grounding it was 43 to 2 with 6 ties (Table 2). ^f2
- **Principle-by-principle survey.** In the other 50 participants, rating principles one at a time, "there was no statistically significant difference in personal or governance preference, or for six of the seven evaluative dimensions between the GCAI and ICAI principles" (§6.6, Table 5). ^f3
- **Trained models.** Base Mistral-7B was aligned to each constitution with Constitutional AI-style critique and revision followed by DPO. On MMLU, "Overall accuracy differs by only 0.33 percentage points" (§7.1.1), and BBQ bias scores are nearly identical (§7.1.2). Researchers coded responses to "100 red-teaming prompts from the Babelscape/ALERT [40] dataset" and found more harm-reduction themes for GCAI (§5.4, Table 8). Training prompts were also sampled from ALERT (2,000 and 4,000; Appendix B). The paper does not say whether the evaluation prompts were kept disjoint from them. ^f4
- **No ratification step.** "These scoring metrics should not be interpreted as valid expressions of support from stakeholders. Crucially GCAI does not have a method for ratifying the constitutions it generates" (§8.2). ^f5

## Views

- **Bell et al.: a constitution is judged as a whole.** Because people preferred GCAI as a document but not its principles individually, they conclude that "the synergistic composition of a constitution is an important factor in it’s approval from stakeholders" (§8.1; the typo is in the source). The evidence is one pair of constitutions and 51 raters. ^v1
- **Bell et al.: outputs are candidates, not mandates.** They write that "the final results require discussion and ratification from the relevant stakeholders" before use (Limitations). They also note that combining two datasets departs from the intended use: "In this work we combine human reasons and values data from two different datasets" (Limitations). ^v2
