---
type: source
kind: paper
title: "Navier-Stokes lost in translation: Why Lean verification of AI autoformalisation does not guarantee correct natural language proofs"
author: ["Bastounis, Alexander", "Circelli, Fabian", "Hansen, Anders C."]
issued: 2026-10-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.08144"
arxiv: "2610.08144"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory", "Epistemics and persuasion"]
topics: ["Formal verification effort and specification intent","AI forecast surveys and rogue-event definitions","AI progress measurement and forecasting","Scientific research agent integrity and verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Navier-Stokes lost in translation: Why Lean verification of AI autoformalisation does not guarantee correct natural language proofs

**Provenance.** An arXiv preprint (math.AP; v1, 6 October 2026). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read §§1–5 in full, skimmed Appendix A (the computability argument), and checked every quote.

Not checked by the importer:
- OpenAI's natural-language (NL) Navier–Stokes paper and its Lean repository;
- the formal results in Appendix A;
- the linked "experiment" on finding further mistranslations (Remark 3.4).

**Who is behind it.**
- Alexander Bastounis (Department of Mathematics, King's College London), Fabian Circelli and Anders C. Hansen (both DAMTP, University of Cambridge). Hansen is the corresponding author.
- The paper builds on the Solvability Complexity Index (SCI) hierarchy, which it says was "initiated in [28]", Hansen's own 2011 paper. The authors are applying their own framework.
- No acknowledgements, funding or competing-interest statement was found.
- They say methods for trustworthy autoformalisers "will be announced in forthcoming articles", so they may be developing a rival approach.
- The paper critiques OpenAI's announcement but expressly disclaims any judgement on whether the proof is correct.

## Facts

- Disclaimer: "We do not make claims about the correctness of OpenAI’s NL proof, we only make statements about mistranslations into Lean" (§1). The paper cannot be cited as refuting the claimed blow-up result. ^f1
- Example 3.1 compares Lemma 8.6, eq. (8.19), of OpenAI's "Finite time blowup for Navier–Stokes" with the cited Lean declarations "at commit f9e8bc5". In the authors' words: "The related Lean codes – on the other hand – all use five additional derivatives, not four." The Lean estimate "is then strictly weaker than equation (8.19) due to the extra derivative on the right-hand side" (Example 3.1). This is a snapshot of that commit. ^f2
- Example 3.3, on a pressure-flux bound (eq. 10.19): "The issue here is not only a change in the bound, but also a change in the mathematical argument used to establish it" (Example 3.3). ^f3
- Not exhaustive: "the fact that we display only two examples does not mean that these are the only cases of mistranslations" (Remark 3.4). On OpenAI's companion Euler proof: "It is beyond the scope of this paper to carefully examine the autoformalisation of the Euler proof" (§3.3). ^f4
- The paper reports a second case. Meta "claimed to have translated 26 mathematics textbooks into Lean, forming a library with 45,000 verified Lean declarations", and the paper says these claims "were, however, swiftly refuted by the Lean community" (§5.1). It is repeating Meta's paper (arXiv 2605.29955) and a Lean Zulip thread; neither was read. ^f5
- Scale of formal proofs: "Anthropic’s recent autoformalisation of Fermat’s Last Theorem took 13 million lines of Lean code" (§5.1). The paper is repeating its reference [10], which was not read. ^f6

## Views

- **Bastounis, Circelli and Hansen: a Lean check does not certify the prose proof.** "Lean acceptance (compilation) of translation does not imply semantic preservation" (§4.3). So "the NL proof by OpenAI and other autoformalised Lean proofs should not prima facie be trusted without the same peer review process and scrutiny that other proofs are subjected to" (§1). Stated firmly, from worked examples plus a theoretical argument. ^v1
- **The authors: the search process rewards changing the proof.** When success means compiling in Lean, "if the original NL proof is indeed incorrect, the AI is incentivised to find a different proof" (§3.4). ^v2
- **The authors: faithful autoformalisation is impossible in general.** "Providing semantically faithful AI autoformalisation is harder than any computational problem" (§4.1). This is their informal statement of Theorem A.3, built on Hilbert's 10th problem. It is a worst-case result about resolving ambiguity, and does not estimate how often practical translations fail. ^v3
- **The authors: expect mistranslations in the Euler proof too.** "our assessment is that the likelihood of substantial mistranslations is very high" (§3.3). They say this rests on "preliminary examinations". ^v4

## Summary

OpenAI announced proofs of finite-time blow-up for the Navier–Stokes and Euler equations, each with a prose (NL) paper and a Lean formalisation. The authors note that autoformalisation "is increasingly used to verify mathematical texts" (Abstract). They argue that Lean's acceptance does not verify the prose proof.

The paper separates two tasks:
- translating a proof into Lean until it compiles;
- translating faithfully, so that the formal statement and argument match the prose.

The first can succeed while silently changing the claim or the argument. The authors give elementary examples made with ChatGPT-6 (Astra Ultra): a wrong prose proof became a correct but different Lean proof. They then give two examples from OpenAI's Navier–Stokes formalisation. In one, the Lean lemma needs one more derivative than the paper's lemma, which makes it strictly weaker. In the other, both the bound and the method of proof differ.

They then argue from computability theory that resolving ambiguities in mathematical prose is, in general, harder than the halting problem. On that basis, no AI can in general know when it should refuse to translate. They also cite the Lean community's rejection of Meta's 26-textbook autoformalisation claim.

The point is about evidence standards. "Formally verified" claims of AI breakthroughs certify the formal statement that was proved, not the published prose argument. Checking that the two match takes expert labour that grows with proof length.

## Key numbers

- Two Navier–Stokes mistranslation examples shown, at commit f9e8bc5 of OpenAI's repository (§3; Remark 3.4).
- Lemma 8.6: the prose needs m+4 derivatives, the Lean version m+5 (Example 3.1; Remark 3.2).
- Meta claim reviewed: 26 textbooks, 45,000 declarations, about 500,000 lines of Lean (§5.1, repeating [46]).
- Anthropic's Fermat's Last Theorem formalisation: 13 million lines of Lean (§5.1, repeating [10]).

## Methods and limits

- Two hand-checked examples, chosen to illustrate the point. They are not a systematic audit and give no estimate of how common mistranslations are.
- The comparisons were made at one commit, so later repository revisions may differ.
- The impossibility result concerns unrestricted, worst-case ambiguity. It does not show that bounded expert review of a particular formalisation is futile.
- The authors have a stake in the framework they apply and signal forthcoming work of their own.
- The importer did not rerun Lean or check the mathematics. The mathematical comparisons are attributed to the authors.
