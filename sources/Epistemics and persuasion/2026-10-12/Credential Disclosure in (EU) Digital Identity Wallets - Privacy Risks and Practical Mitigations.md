---
type: source
kind: paper
title: "Credential Disclosure in (EU) Digital Identity Wallets: Privacy Risks and Practical Mitigations"
author: ["Zingg, Sheila", "Lain, Daniele", "Nakatsuka, Yoshimichi", "Kostiainen, Kari", "Bechtold, Stefan", "Čapkun, Srdjan"]
issued: 2026-06-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.06354"
arxiv: "2606.06354"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification","Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Credential Disclosure in (EU) Digital Identity Wallets: Privacy Risks and Practical Mitigations

**Provenance.**
- An arXiv preprint (cs.CR). v1, posted 4 June 2026, is the only version. No journal or conference version was found.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv HTML of v1 with `fetch-source`: §§1–7 in full, plus the Appendix A ethics statement. The other appendices and the figures were not read.
- **Checks.**
  - The dot's quotes ("not providing any real data", "selective disclosure") are verbatim.
  - Its sample sizes and the 15%→7% result were confirmed.
  - Its point that the paper miscalculates 7% of 10 million was confirmed (see ^f6).
  - The dot's unattributed judgements were removed.
- Lowered from tier 1 to 2: a solid single study on a narrow intervention.

**Who is behind it.**
- All six authors give ETH Zurich as their affiliation. They work in security and privacy.
- They designed and evaluated their own "Credential Assistant", so this is authors grading their own tool.
- Participants were recruited on Prolific and paid about $6.7 for 25 minutes (§4.1, §4.2). The studies had IRB approval (Appendix A).
- No funding or competing-interest statement was found in the text read.

## Facts

- **Two studies.**
  - A survey of 27 experts ("3 law, 15 cybersecurity, 5 policy, and 4 ethics") and 1,035 valid users (of 1,107) living in Germany, Italy or France. They judged 14 credentials against 166 websites in 17 categories (§4.1).
  - A user study with 1,002 valid EU residents (of 1,024), each shown 20 simulated credential requests. "Users did not have to navigate a real or simulated website" (§4.2).
  ^f1
- **Ground truth set by the researchers.** "3 members of the research team categorized all credential-website category pairs" as justified, unjustified or uncertain, discussing disagreements until they agreed. The categories were then checked against the expert survey (§3.3 Ground Truth; Appendix B, not read). ^f2
- **The assistant helps.** "For 3 out of 4 designs, the results show a significant decrease" in mistakes (Fisher's exact test, p ≤ 0.05). The average mistake rate fell from about 15% to about 7% with expert recommendations. The paper calls this a drop of about 8%; it is 8 percentage points (§5.2 Reduction of Mistakes; §6.1). ^f3
- **A wrong assistant hurts.** When the assistant showed mistakes, the control group always made fewer errors. This was significant for "3 out of the 8 Credential Assistant versions". Excluding the unlikely double-error cases, mistakes rose about 5 points, for example from about 9% to about 14% (§5.2 Potential for Misleading). ^f4
- **More oversharing in response to a request.**
  - Users shared more when faced with a request than they said they would in the survey. For example, about 31% disclosed medical records to LinkedIn, against about 0% saying they would (§5.1 Collecting User Opinions).
  - In the survey, about 20% said they "would disclose their official ID to news websites" (§5.3).
  - The abstract words the 20% as users who "disclosed", but it is a stated survey choice.
  ^f5
- **An arithmetic slip.** In §6.1 ("Why This Matters"), the authors write: "if the EUDI is used by 10 million users, this would still put the data of 70’000 users at risk". 7% of 10 million is 700,000. The §5.3 example (9% of a million users gives 90,000 IDs) is correct. ^f6
- **Limits the authors state.**
  - "users may have disclosed more freely as they were not providing any real data" (§7 Simulated Environment).
  - Selective disclosure of single attributes, which the EUDI wallet will support, was omitted: "Including this into our study would have made it too complex" (§7 Selective Disclosure).
  ^f7

## Views

- **Zingg et al.: add a disclosure assistant to the EUDI Wallet.** "we recommend adding a Credential Assistant to the EUDI Wallet". Nudges should be shown selectively, and in risky cases "the nudge should be intrusive (e.g., similar to browser warnings)" (§6.2). The abstract adds that "stronger interventions may be necessary, especially for sensitive attributes". ^v1
- **The authors: the verifier registry does not stop over-claiming.** The registration safeguard "does not protect against over-claiming: the EUDI framework lacks any systematic, scalable expert review of whether a website genuinely needs the attributes it registers". They propose using the assistant's data to flag registrations for expert review (§6.2). ^v2
- **The authors: harvested credentials enable impersonation.** Overshared EUDI data could feed SIM-swapping, call-in identity fraud, and deepfakes that defeat bank liveness checks (§6.1). This is argued from prior work; the study did not test it. ^v3

## Summary

The EU plans to roll out the EUDI digital identity wallet by late 2026. It will let websites request official credentials (ID card, diploma, health insurance and so on) directly from users' phones. The authors ask whether people will overshare, and whether a simple decision-time aid helps.

A survey of 1,035 users and 27 experts mapped which credentials people would give to which kinds of website. A simulated study with 1,002 EU residents then tested a "Credential Assistant" that shows expert recommendations and/or other users' opinions next to each request.

People overshare. Around a fifth said they would give an official ID to a news site, and many more accepted unjustified requests when actually asked than said they would in the survey. Misleading names and misconceptions add to it; for example, users thought a "bank account validation" credential could pay for things.

The assistant cut mistakes from about 15% to about 7%. Low-confidence displays had no effect. A wrong assistant increased mistakes, and age groups responded differently to experts and to peers.

This is evidence that privacy-preserving credential technology does not protect people who simply hand the credential over. Interface and governance choices, such as decision aids and verifier registries, carry much of the protection. The evidence is limited, though.
- Requests were simulated, and no real data was at stake.
- "Mistakes" are defined by the researchers' own categorization.
- Selective disclosure, which real wallets will offer, was left out.
- There was no follow-up over time.
- The assistant was the authors' own design, and the paper contains an arithmetic slip in its scale-up example.

## Key numbers

- 27 experts (3 law, 15 cybersecurity, 5 policy, 4 ethics); 1,035 valid survey users of 1,107; 1,002 valid study participants of 1,024 (§4.1–4.2).
- 14 credentials; 166 websites in 17 categories for users and 15 for experts; 20 scenarios per study participant (§4.1–4.2).
- Mistakes: about 15% → about 7% with expert recommendations; significant in 3 of 4 correct designs (§5.2).
- Misleading assistant: significant harm in 3 of 8 versions; about +5 points (about 9% → 14%) (§5.2).
- About 20% of survey users would share an official ID with news sites (§5.3).
- Standard-confidence assistant raised disclosure from about 63% to about 74% (§5.2, Impact of Confidence).
- Experts needed: 24 on average for ±5-point precision (§5.1).
- Error in the paper: 7% of 10 million is given as 70,000; it is 700,000 (§6.1).

## Methods and limits

- **Simulated, low-stakes decisions.** No real data, no dark patterns and no service lock-out. The authors note that both could push behaviour either way.
- **Researcher-defined ground truth.** "Mistakes" depend on three researchers' labels, partly checked against the expert survey.
- **No selective disclosure and limited context.** Undersharing results are unreliable, as the authors acknowledge.
- **Self-evaluation.** The authors built the assistant they test. There was no follow-up on lasting behaviour.
- **Sampling.** Prolific samples. The survey covered residents of three countries; the study recruited across the EU.
