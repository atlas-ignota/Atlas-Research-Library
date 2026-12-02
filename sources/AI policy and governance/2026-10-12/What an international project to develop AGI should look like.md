---
type: source
kind: post
title: "What an international project to develop AGI should look like"
author: ["MacAskill, William"]
issued: 2026-01-26
publisher: "Forethought"
link: "https://www.forethought.org/research/what-an-international-project-to-develop-agi-should-look-like"
accessed: 2026-10-12
tier: 2
areas: ["AI policy and governance", "Internal power seizure"]
topics: ["International AGI project proposals and precedents","Design and performance of international organisations","Shared model custody and continuing runtime vetoes"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# What an international project to develop AGI should look like

**Provenance.**
- A research note by William MacAskill, published on Forethought's website on 26 January 2026. It is part 1 of 7 of "The international AGI project series" and ends with an appendix giving "a plain English draft of a treaty". The page offers AI-narrated audio (21:21) and a PDF. The page metadata links crossposts on LessWrong and the EA Forum, both with the URL slug "my-favourite-version-of-an-international-agi-project". The crossposts were not read.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer used `fetch-source` to read the full web text, including the pros-and-cons table, the proposal table and the draft treaty. Footnotes 1–12 were read from the page source.
- The importer checked the draft's three quotes, and all held. It also confirmed the dot's finding that the narrative and the draft treaty differ on the voting rule for major decisions, and found a second inconsistency (see Methods and limits).

**Who is behind it.**
- MacAskill is a Senior Research Fellow at Forethought and sits on its Board (About page, read 2026-10-12). Forethought is a UK non-profit "funded by generous donations from private individuals" and one of the library's organizations. The note thanks Rose Hadshar "for help with editing", and footnote 8 credits Lukas Finnveden with one design idea.
- It is a single author's advocacy proposal, written in the first person. The author is open about its US-centred feasibility premise and about being unsure whether it is desirable (f1, v1).
- The note names Anthropic, OpenAI and Google DeepMind as possible contractors, but no relationship with them is stated.

## Facts

- **Status and later doubts.** The note comes from "a research avenue that I don’t currently plan to pursue further". Footnote 3 adds: "I’ve become more hesitant about the desirability of an international AGI project since first writing this", because MacAskill now puts more weight on the software-only intelligence explosion being relatively muted "and on alignment being solved through ordinary commercial incentives". ^f1
- **Membership.** The founding members are the Five Eyes plus the Netherlands, Japan, South Korea and Germany, excluding Taiwan (which may join as "Chinese Taipei"). Others, including China, are invited as non-founding members. "China is not proposed as a founding member on the presumption that the US wouldn’t accept that proposal" (A best guess proposal: Membership; footnote 6). ^f2
- **Equity and votes.** "The US gets 52% of votes." The other founding members get 15%, 10% is reserved for countries in good standing (5% per country, 5% by population), and non-founding members can buy the remaining 23%, "but only countries get voting rights". Footnote 4 justifies the US majority "assuming that the US is essential to the success of such plans, and that the US would not agree to having less influence than this". The board is made up of "representatives from all countries with more than 1% of investment in the project" (Governance structure; Vote distribution). ^f3
- **Voting rule: narrative and treaty differ.** The proposal table says: "For major decisions, a two-thirds majority and agreement from at least ⅔ of Founding Members" (Voting rule). The draft treaty says only: "Major decisions are made by supermajority (⅔) vote share" (Appendix → Governance of Intelsat for AGI). The treaty's major decisions include choosing the contracted lab, model-spec constraints, deployment, weight release, membership, good standing, amendments and enforcement. ^f4
- **Physical checks on the US.** Project datacenters are 50% in the US and have "kill switches which leadership from all founding members have access to". The note says "Kill switches are to guard against defection by the US" (Compute). Footnote 8 concedes "Plausibly, the US wouldn’t stand for this" and offers a weaker variant in which "Each founding member has the ability to destroy its own GPUs at any time". Weight protection is conditional: "If technically feasible, model weights are encrypted and parts are distributed to each of the Founding Members, and can only be unencrypted if ⅔ of founding members agree to do so" (Infosecurity). ^f5
- **Non-members.** Countries that stop training frontier models are "in good standing" and receive cheap restricted API access, the right to trade AI products, sovereignty commitments and equity. Those not in good standing "are consequently shut out of AI-related trade" (Non-members). The draft treaty sets the compute threshold at 10^27 FLOP (Appendix → Obligations on member countries). ^f6
- **Scale and timing.** The project "Funds training runs that are considerably larger (e.g. 3x or 10x larger) than would happen otherwise". The note asserts, without a source in the text read, that "the largest training run will cost $1T by the end of the decade" (AI development). Under the draft treaty the arrangement is interim: "Definitive arrangements will be made not more than five years after the development of AGI or in 2045, whichever comes sooner" (Appendix → Preamble). ^f7

## Views

- **MacAskill: tentatively for.** "I tentatively think that an international AGI project is feasible and desirable." Held more confidently: "I think that it is valuable to develop the best versions of such a project in more detail", in case a sudden shift in politics makes a project likely (Introduction). MacAskill's hesitations: "how unusual this governance regime would be, risks from worse decision-making and bureaucracy, and risks of concentration of power" compared with well-regulated private development (Is an international AGI project desirable?). ^v1
- **MacAskill: where the gains come from.** Most of the value comes from a de facto or de jure monopoly on AGI development and from a project that "curtails the ability of the front-running country to slide into a dictatorship" (General desiderata). ^v2
- **MacAskill: accepts acceleration in exchange for control.** "I would gladly trade earlier-AGI for the developers having more control over AGI development, including the ability to stop and start" (AI development). ^v3
- **MacAskill: why the US would join.** The carrots are cost-sharing, allied talent, supply-chain security and checks on power. The sticks are allies withholding chips and EUV tools, supplying China, banning their citizens from US projects, closing markets, threats of attack, or an "Airbus for AGI". Because the asks of the US are modest, "these threats might not even need to be particularly credible". MacAskill thinks the scenario in which US elites do not expect an intelligence explosion is the more likely one, and in that scenario the project is less likely (Why would the US join this project?). ^v4
- **MacAskill on the narrow coalition.** "We aren’t happy about this", but it "may be the only feasible way to obtain some degree of meaningful international governance over AGI" (Membership rationale). ^v5

## Summary

MacAskill sets out the pros and cons of an international AGI project against three alternatives: a US-only government project, regulated private development, and a UN-led global project. The tentative conclusion is that a democratic-coalition project is the most desirable feasible option. The rest of the note is a deliberately concrete design, "Intelsat for AGI", modelled on [[Intelsat as a Model for International AGI Governance]].

The core of the design is a US-majority, equity-weighted organisation. The US holds 52% of votes, which lets it decide ordinary matters while needing allies for major ones. Under it sit a founding group chosen for existing intelligence-sharing (the Five Eyes) and for semiconductor leverage (the Netherlands, Japan, South Korea, Germany); a monopoly on frontier training among members; benefits for outsiders conditional on their not training frontier models; and contracting out of development to existing labs. Against US defection the design relies on physical and cryptographic checks: kill switches held by all founding members, and model weights split by encryption. The author concedes that the US might reject the first, and that the second works only "If technically feasible".

The appendix turns this into a plain-English treaty with definitions of "safe", "secure" and "beneficial", a 10^27 FLOP threshold, and an interim term ending at the latest in 2045.

The note is useful as a worked specification to stress-test, not as evidence. It shows how much of the anti-concentration case rests on unbuilt mechanisms (multi-party kill switches, split-key weights) and on a US willingness the author doubts. The author has since become less sure the project is desirable at all (f1). The underlying argument is in [[AGI and World Government]], and a narrower monopoly is proposed in [[International AI projects and differential AI development]].

## Key numbers

- Equity and votes: US 52%; other founding members 15%; 10% reserved for countries in good standing (5% equal, 5% by population); 23% for sale to non-founding members (Vote distribution; Appendix → Governance).
- Board seats go to countries with more than 1% of investment (Governance structure).
- Major decisions need ⅔ of vote share, plus ⅔ of founding members in the narrative only (f4).
- 50% of compute on US territory (Compute; Appendix → Governance).
- Training runs "3x or 10x larger" than otherwise; the author's claim that the largest run will cost $1T by the end of the decade (AI development).
- Compute threshold 10^27 FLOP (Appendix → Obligations on member countries).
- Company members need a market cap above $1T (Appendix → Non-founding members).
- Definitive arrangements due five years after AGI or in 2045, whichever is sooner (Appendix → Preamble).

## Methods and limits

- **Self-described rough proposal.** The author says the note aims to be concrete "at the cost of being almost certainly off-base in the specifics" (Introduction). There is no consultation with governments, no feasibility testing and no technical analysis of the kill-switch or split-key designs.
- **Internal inconsistencies.**
  - The founding-member ⅔ requirement for major decisions appears in the narrative but not in the draft treaty (f4).
  - The outside-training rule appears in three versions. The summary says members "agree to ban all frontier training runs outside of the project". The AI development section says "Members agree to stop training frontier models for AI R&D outside of the international project". The treaty allows runs above 10^27 FLOP with approval and oversight.
- **Author's judgment.** The pros-and-cons comparison is the author's judgment, not a structured evaluation.
- **US-centred premise.** The feasibility premise is explicitly US-centred (footnote 4).

## Threshold and runtime meaning — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Re-read the fetched article's Membership, Compute and Infosecurity passages while researching whether the safeguards bind a host country after seizure. No technical implementation is specified by this source; the engineering evidence is separate.

**Fact.** The article makes decryption conditional on agreement by "⅔ of founding members" (Infosecurity); it separately gives every founding leadership access to a kill switch (Compute). As of January 26, 2026; original proposal, not an implementation result. ^c2-20261015-seizure-f1

**View — Library inference.** A decryption threshold and an individual shutdown veto are distinct governance properties. For the nine founders listed in the proposal's main membership list, six can authorize decryption; four refusals are needed to block that threshold. One founder therefore has no individual decryption veto under this rule. The source does not specify a key-sharing algorithm, an execution protocol, recurrent authorization, erasure of running plaintext, or resistance to a malicious local operator. ^c2-20261015-seizure-v1

**View — engineering cross-check.** Independent key custody can constrain new decryption, while an already-loaded model requires continuing enforcement. See [[AWS unusable KMS keys - Revocation does not detach a running volume]] and [[AIGovTool - Enclave inference veto and prototype limits]]. Computing on persistent shares is another design, with its own collusion and performance bounds: [[PUMA - Shared LLaMA inference and the collusion threshold]] and [[SIGMA - Secure transformer inference costs and custody assumptions]]. These sources do not validate the international project at its proposed scale. ^c2-20261015-seizure-v2
