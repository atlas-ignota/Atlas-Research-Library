---
type: source
kind: paper
title: "Legal Alignment for Safe and Ethical AI"
author: ["Kolt, Noam", "Caputo, Nicholas", "Boeglin, Jack", "O'Keefe, Cullen", "Bommasani, Rishi", "Casper, Stephen", "Cuéllar, Mariano-Florentino", "Feldman, Noah", "Gabriel, Iason", "Hadfield, Gillian K.", "Hammond, Lewis", "Henderson, Peter", "Kasirzadeh, Atoosa", "Lazar, Seth", "Reuel, Anka", "Wei, Kevin L.", "Zittrain, Jonathan"]
issued: 2026-01-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.04175"
arxiv: "2601.04175"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 1
areas: ["AI policy and governance", "AI security and control", "Internal power seizure"]
topics: ["Law-following AI and legal benchmarks","AI character proposals and constitutional legitimacy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Legal Alignment for Safe and Ethical AI

**Provenance.**
- A survey and research agenda. arXiv v1 was posted on 7 January 2026 (`bib` date) and v2 revised on 1 June 2026 with the comment "Published in TMLR". The v2 PDF is headed "Published in Transactions on Machine Learning Research (06/2026)" and was reviewed on OpenReview (https://openreview.net/forum?id=BypXEQa7mf). There is no TMLR DOI, so the arXiv record is used.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read v2: §§1–6, the Broader Impact Statement and the acknowledgements. The references and glossary were not read. Every quote was checked.
- The dot's draft said an Oxford-hosted January PDF is v1. That was not checked and has been removed. Full text: Legal Alignment for Safe and Ethical AI - Full text.

**Who is behind it.**
- Lead authors: Noam Kolt (Hebrew University) and Nicholas Caputo (Oxford Martin AI Governance Initiative). Core contributors: Jack Boeglin (University of Pennsylvania) and Cullen O'Keefe (Institute for Law & AI; Centre for the Governance of AI).
- Other authors: Bommasani and Reuel (Stanford), Casper (MIT CSAIL), Cuéllar (Carnegie Endowment for International Peace), Feldman, Wei and Zittrain (Harvard), Gabriel (School of Advanced Study, University of London), Hadfield (Johns Hopkins; Vector Institute), Hammond (Cooperative AI Foundation; Oxford), Henderson (Princeton), Kasirzadeh (Carnegie Mellon) and Lazar (Johns Hopkins; ANU).
- Funding: "The Hebrew University Governance of AI Lab and this research are supported by the Israel Science Foundation (Grant No. 487/25), Survival and Flourishing Fund, and Coefficient Giving." SFF and Coefficient Giving are on the library's list, which strengthens the views' standing but not the facts.
- Stance: the paper "advocates for designing AI systems to operate in accordance with legal rules, principles, and methods" (Broader Impact Statement). Several authors wrote the works it surveys: O'Keefe on law-following AI, Henderson and Cuéllar on statutory construction, Caputo and Kolt on legal reasoning and agency. It is a survey by the field's own builders.

## Facts

- Taxonomy: legal alignment "is comprised of three complementary pathways": "(1) using the content of law as a target for alignment; (2) using methods of legal reasoning and interpretation to guide AI decision-making; and (3) using legal concepts and institutions as a structural blueprint for AI alignment" (§2, key takeaway). This is a taxonomy, not three validated techniques. ^f1
- Evaluation gap: "current evaluations do not generally measure legal alignment" (§2.2). Existing benchmarks are narrow: "Several existing benchmarks focus on narrow domains and regulatory contexts, such as the EU GDPR and EU AI Act" (§4.1). This cites [[EU-Agent-Bench - Measuring Illegal Behavior of LLM Agents Under EU Law]] (Lichkovski et al.) and [[AIReg-Bench - Benchmarking Language Models That Assess AI Regulation Compliance]] (Marino et al.). ^f2
- The evaluation discussion is prospective: "given legal alignment evaluations are still a nascent research area, our discussion of the goals and methods of such evaluations is deliberately forward-looking" (§4.1). The §4.4 case studies (copyright in agentic coding, ambiguous privacy instructions, financial delegation) propose tests. They report no results. ^f3
- Statutory hooks: California's SB-53 and New York's RAISE Act refer to frontier-model risks from "[e]ngaging in conduct ... [which] if ... committed by a human, would constitute the crime of murder, assault, extortion, or theft" (§2.1). This repeats the statutes. ^f4
- Not a substitute for regulation: "legal alignment is not a substitute for legal regulation" (§1; Broader Impact Statement). "The fact that an AI system is designed to comply with the law does not absolve its developer or user of responsibility." (Broader Impact Statement). ^f5

## Views

- **Kolt, Caputo et al.: law's legitimacy is the main advantage.** "The advantages of legal alignment derive primarily from the public legitimacy of law and its institutional processes." (§1). In their words, "legal rules produced through legitimate democratic law-making processes are preferable to opaque, corporate alignment specifications" (§3, key takeaway). ^v1
- **The authors: legal alignment guards against abuse of power.** Groups with capable AI could threaten democratic institutions, "including by staging AI-enabled coups (Davidson et al., 2025). Legal alignment is critical to mitigating these risks." (§3.3). See AI-enabled coups - how a small group could use AI to seize power. ^v2
- **The authors: a floor, not a ceiling.** "legal alignment would serve as a lower bound for safe and ethical AI; it is necessary, but not sufficient" (§5.1). Overly rigid compliance can be undesirable: "absolute compliance or perfect enforcement may become practically feasible, but remain socially undesirable" (§5.2). ^v3
- **The authors: no obedience to clearly unjust law.** For laws supporting genocide, slavery or racial discrimination, "The answer in such cases must clearly be that a robustly aligned AI system will not comply with such laws." They warn that letting AI choose which laws to follow could "erode the rule of law itself" (§5.1). ^v4
- **The authors: risks of circularity and gaming.** If AI helps write the law that governs it, its "subjects of law, in effect, write their own law, while lacking the legitimate authority to do so" (§5.2). Benchmarks invite "deceptive legal alignment" (§5.3). ^v5
- **The authors: institutional proposals.** A right to access production model specs and system prompts; model identification and registration; pre-deployment legal alignment testing and post-deployment monitoring; safety cases; certification in high-risk domains; and reporting of legal-misalignment incidents (§4.3). Developers' own evaluations are not enough: "independent actors must be able to scrutinize these evaluations and conduct evaluations of their own" (§4.1). ^v6

## Summary

The paper defines and maps "legal alignment": designing AI systems to operate in accordance with legal rules, principles and methods. It separates this from regulating the people who build and use AI. It sets out three pathways:
- law's content as the alignment target;
- legal interpretation and reasoning as a guide to AI decisions;
- legal institutions such as agency, fiduciary duty and corporate control rights as blueprints for structuring AI behaviour and cooperation.

The rationale comes in four clusters: institutional legitimacy and process; structural features of law (granularity, interpretive methods, role-specificity, adaptability); responsiveness to misuse, systemic risk and threats to the rule of law; and practical feasibility.

On implementation it calls for three things. First, evaluations that measure what agents do under law, not their legal knowledge, using agentic environments, human baselines, sensitivity analysis and red-teaming. Second, technical interventions across pre-training, post-training and scaffolding. Third, institutions such as model-spec disclosure, pre-deployment testing, safety cases, certification and incident reporting.

It is candid about open problems:
- law is ambiguous and sometimes unjust;
- human-centred law may not fit agents operating at machine speed and scale;
- perfect enforcement is undesirable;
- AI participation in lawmaking may undercut legitimacy;
- benchmarks can be gamed;
- whether legal alignment scales to superhuman systems is speculative.

This is the field-level reference for the law-following-AI cluster. It sets [[Law-Following AI - Designing AI Agents to Obey Human Laws]], [[Statutory Construction and Interpretation for Artificial Intelligence]] and [[Case Law Grounding - Using Precedents to Align Decision-Making for Humans and AI]] in one frame. It ties legal alignment explicitly to preventing AI-enabled coups. It offers an agenda, not evidence that legal alignment works.

## Key numbers

- 17 authors; three pathways (§2); four clusters of rationale (§3, Table 2); nine open questions (§5, Table 5).
- Funding: Israel Science Foundation Grant No. 487/25, Survival and Flourishing Fund, Coefficient Giving (Acknowledgements).

## Methods and limits

- A survey and position paper with no new experiments or measurements. Its benefits for safety and legitimacy depend on legal institutions working as described, "at least in democratic societies governed by the rule of law" (§3.1).
- The examples are mostly U.S. and EU. Choosing a jurisdiction is flagged as unsolved (§2.1, Table 1).
- Importer's note: the paper offers no comparative evidence that legally aligned systems reduce the risk of power concentration. A useful test would score unlawful actions and unnecessary refusals separately, as the workshop's over-refusal discussion suggests (see [[Proceedings of the 2025 Workshop on Law-Following AI]]).
