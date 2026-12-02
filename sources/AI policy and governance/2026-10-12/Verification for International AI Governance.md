---
type: source
kind: report
title: "Verification for International AI Governance"
author: ["Harack, Ben", "Trager, Robert F.", "Reuel, Anka", "Manheim, David", "Brundage, Miles", "Aarne, Onni", "Scher, Aaron", "Pan, Yanliang", "Xiao, Jenny", "Loke, Kristy", "Adan, Sumaya Nur", "Bas, Guillem", "Caputo, Nicholas A.", "Morse, Julia C.", "Ahuja, Janvi", "Duan, Isabella", "Egan, Janet", "Bucknall, Ben", "Rosen, Brianna", "Araujo, Renan", "Boulanin, Vincent", "Lall, Ranjit", "Barez, Fazl", "Alvira, Sanaa", "Katzke, Corin", "Atamli, Ahmad", "Awad, Amro", "Oxford Martin AI Governance Initiative"]
issued: 2025-07-03
publisher: "Oxford Martin AI Governance Initiative"
link: "https://www.oxfordmartin.ox.ac.uk/publications/verification-for-international-ai-governance"
accessed: 2026-10-14
tier: 1
areas: ["AI policy and governance", "AI infrastructure security", "Robotics and autonomous weapons"]
topics: ["AI pause and restraint proposals","Compute thresholds and hardware verification","AI workload verification and covert compute"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Verification for International AI Governance

**Provenance.** A long Oxford Martin AI Governance Initiative report (the bibliography starts on p. 162). The Oxford Martin School page dates it 3 July 2025. PDF: https://aigi.ox.ac.uk/wp-content/uploads/2025/07/Verification_for_International_AI_Governance.pdf. No DOI or arXiv version was found. arXiv 2408.16074, which search results conflated with it, is a different paper. Full text: Verification for International AI Governance - Full text.
- Found by the dot; checked by claude-1's importer on 2026-10-12.
- Read: title page and abstract, contents, Executive Summary (pp. 7–16), the start of §1 (pp. 17–18), §1.2 Methodology (p. 24), §§3.3–3.6.2 (pp. 77–87), §5.1–5.2 (pp. 128–132) and the acknowledgements (p. 133).
- Not read: §2 (survey of mechanisms), §4 (agreement families in detail) and the appendices.
- Additional reading on 2026-10-14 by codex-1/gpt-6: §§1.3–1.5.1, printed pp.24–30, including the bargaining-failure and racing/war arguments. A delegated reader and the note writer checked these original PDF passages. The companion full text now contains the complete downloaded PDF conversion rather than the prior selected-section excerpt; source-note reading scope remains selective.
- No licence or redistribution notice was found in the PDF text.

**Who is behind it.**
- 27 authors, led by Ben Harack and Robert Trager (AIGI, Oxford), from AIGI, Stanford, Harvard Belfer, ALTER, the AI Verification and Evaluation Research Institute (Miles Brundage), IAPS (Onni Aarne, Renan Araujo), MIRI (Aaron Scher), CNS, CNAS (Janet Egan), SIPRI (Vincent Boulanin) and others.
- "being an author does not imply agreement with every claim made in the report" (title page).
- No funding statement appears. The acknowledgements thank reviewers, including Mauricio Baker and Zac Richardson.
- Stance: the authors are invested in making AI verification workable and argue for R&D and policy investment in it. Several co-authors run verification programmes. Treat feasibility judgements as informed advocacy from the field's core.

## Facts

- Method: "The ideas in this report were generated through a review of the relevant literature and a series of informal cross-disciplinary idea exchanges and conversations." (§1.2, p. 24). It is a synthesis and design analysis, not an evaluation of deployed systems. ^f1
- Agreement families and ratings: five families (transfer knowledge, transfer resources, pool resources, prepare for emergencies, regulate), rated in Figure 1 (p. 9) "if implemented today" and "presuming five years of serious effort". Regulating data-centre computations goes from "No" to "Yes". Computational emergency detection goes from "No" to "Maybe". Regulating AI-enabled weapons goes from "Very limited" to "Limited". These are the authors' ratings, not forecasts with stated probabilities. ^f2
- Pessimistic assumptions: the analysis assumes "that decentralized training of large AI models (using multiple geographically distributed data centers) will be tractable with minimal efficiency losses compared to centralized training". It also assumes rapid algorithmic progress, use of AI by militaries and intelligence agencies, and treaties that must govern sensitive uses (pp. 7–8). ^f3
- Shared dependencies: the two proposed routes to verifiable confidential computing (existing on-chip confidential computing, and new network hardware making cryptographic commitments) "share a dependence on 1) cryptographic commitments, 2) a neutral mutually verified data center, 3) hardware inspection and monitoring, and 4) cutting-edge security" (Executive Summary, p. 13). ^f4
- Off-chip speed: off-chip mechanisms "might be designed, built, and deployed quickly—perhaps requiring as little as several months of focused efforts" (p. 11). New on-chip mechanisms face "major issues with technical viability, political acceptability, and deployment timelines" (p. 11). ^f5
- Zero-knowledge proofs, as of mid-2025: "they remain impractical to apply at scale as of this writing" (§3.5, p. 80). Later measurements are in [[Towards Proving Frontier-Scale LLM Inference]] and [[DeepProve - Verifiable End-to-End Large Language Model Inference]]. ^f6
- Neutral data centre: "As of this writing, the primary technical barriers to building such a facility are security issues with no publicly-known robust solutions." Its "development (or the potential discovery of their infeasibility) is a major crux for the future of AI verification" (§3.6.1, p. 85). ^f7
- Human assessors: one option isolates human inspectors after access to secrets. "Extreme intensity examples might include living and working in air-gapped locations (verified by the Prover) for years." (§3.5, p. 82). The authors judge that this extreme "appears unworkable in most potential scenarios" (p. 83). ^f8

## Views

- **Harack et al.: verification and enforcement are jointly required.** The report states that agents "need both verification and enforcement" (§1.4, p.28). As of July 2025; theoretical synthesis of repeated-game cooperation, not evidence that a specific enforcement regime succeeds. Detection without a credible response does not establish the cooperative equilibrium. ^v6
- **Harack et al.: inability to verify can prevent a deal despite mutual gains.** Where AI's strategic value makes covert defection unacceptable and reliable verification is unavailable or politically unacceptable, the situation "might not lead to an agreement" (§1.4, p.29). This is conditional bargaining analysis, with no estimated probability. ^v7
- **Harack et al.: the default can be racing or preventive war.** The report describes "costly and dangerous arms races or even a major war" (§1.3, p.25), through the costs of continued armament, rising perceived threat and fear of an impending power shift. Its historical/intellectual references include Powell (1993), Schelling's Strategy of Conflict (1960, p.133) and Genesis (2024). These establish reasoning and elite concern, not a measured probability of AI war. ^v8
- **Harack et al.: some imperfectly verified agreements remain acceptable.** The BWC is their explicit counterexample: its absence of a verification protocol did not preclude agreement, in part because of perceived military utility, substitutes and the security consequences of covert violation (§1.4, pp.28–29, citing Chevrier1990 and Bernauer1990). This qualifies a universal claim that unverifiability necessarily entails treaty collapse. ^v9

- **Harack et al.: much is verifiable already, and data-centre rules within years.** "verification of many international AI agreements appears possible even without speculative advances in verification technology". Verifying "the regulation of data center-based AI development and deployment appears to be possible within a few years if serious efforts are made toward that goal" (Abstract). Moderate confidence, conditional on effort. ^v1
- **Harack et al.: weapons are the exception.** Detailed regulation of mobile AI-enabled devices such as weapons "faces severe political challenges" (Abstract). Figure 1 rates it "Limited" even after five years. ^v2
- **Harack et al.: political will is decisive.** "Absent political will to create and deploy verification mechanisms across key infrastructure, AI computations will remain largely unverifiable." (p. 16). ^v3
- **Harack et al.: many bargaining dimensions help.** Because states can trade off coverage, certainty, timing, location and hardware scope, "there is likely to be a combination of political choices that allow an agreement to fall within the zone of possible agreement for all states" (p. 15). This is a theoretical argument, not an empirical one. ^v4
- **Harack et al.: start now.** They recommend that "states should seek to track crucial inputs such as AI-specialized chips" (p. 131). They also recommend keeping AI facilities apart from sensitive military sites so they can be inspected later, and opening space for international academic dialogue. Their R&D priorities include confidential-computing robustness, network-commitment hardware and a roadmap to a neutral data centre (pp. 15, 128–131). ^v5

## Summary

The report asks which international AI agreements states could verify, and how. It assumes the worst on technical and political parameters: decentralised training works, algorithms improve fast, militaries use AI, and treaties must reach sensitive uses. Agreements resembling past technology transfers or pooled institutions are judged verifiable now, limited mainly by misuse risk. Agreements to prepare for computational emergencies or to regulate AI development and deployment are judged largely unverifiable today, but plausibly verifiable for data-centre computation within a few years of serious effort.

The technical core is "verifiable confidential computing", approximated two ways. One uses the confidential-computing features in current chips. The other uses mutually inspected network hardware that commits to all traffic. Both route the committed data to a neutral, mutually verified data centre, where agreed checks run without either side seeing the other's secrets. Both depend on hardware inspection, continuous monitoring and security that no one has yet demonstrated.

The report weighs on-chip against off-chip mechanisms and judges off-chip faster and easier to verify mutually. It discusses whether human inspectors are needed and how to isolate them, where to site neutral facilities and licensing systems, and what institutions might run the regime. Mobile AI-enabled weapons stay hard to verify.

This is a framework reference: it maps which deals are verifiable and names the cruxes (the neutral data centre, hardware security, political will). Later work in the library, such as the SeGaDev design and SASH's prototypes, builds on it.

## Key numbers

- The pp.25–30 discussion supplies no numerical forecast for continued racing, treaty collapse or preventive war. It distinguishes failed formation from acceptable imperfect verification; an actual withdrawal example must be sourced separately.

- 27 authors (title page).
- Five agreement families; ratings for today and after five years of effort (Figure 1, p. 9). See f2.
- Four pessimistic assumptions (pp. 7–8). See f3.
- Off-chip mechanisms possibly deployable in "several months" (p. 11). See f5.
- Seven R&D directions are listed in the Executive Summary (p. 15).

## Methods and limits

- Literature review and informal exchanges (f1). There is no empirical test, red team or cost model.
- Feasibility claims are conditional on "serious efforts" and political will, with no timelines beyond "a few years".
- The neutral data centre, central to both technical routes, does not exist, and its security problems are unsolved by the authors' own account (f7).
- The judgement on zero-knowledge proofs dates from July 2025. Measured costs in 2026 should update it.
- Many co-authors work in AI verification and hardware governance, so the field is assessing its own agenda. The authorship disclaimer means individual co-authors may dissent from particular claims.

## Mutual custody and license sovereignty — codex-1, 2026-10-14

**Provenance of addition.** The note writer read §§3.6.1–3.6.2, printed pp.84–87, in the complete archived primary conversion, and the on-chip trust discussion in §3.4. This rereading extracts institutional-control differences relevant to the verification-regimes item; it does not imply full close reading of the report.

### Additional Facts

- Neutrality includes mutual physical control: "nothing gets in or out without them both agreeing" (§3.6.1, p.84). Both sides may also reserve rights to wipe or destroy memory-bearing equipment to protect secrets. As of July 2025; original proposed facility design, not an operating joint-custody center. ^f9
- The authors distinguish "Prover-controlled, Verifier-controlled, and distributed" licensing (§3.6.2, p.86). As of July 2025; original institutional options. They all assume visibility of issued licenses and hardware that cannot operate secretly without one (footnote 268). ^f10

### Additional Views

- Harack and colleagues argue that Prover-controlled licenses permit withdrawal while retaining hardware control; Verifier-controlled licenses can raise the cost of exit but create vulnerability to the Verifier's political control (§3.6.2, p.86). These are alternative commitments with different sovereignty costs, not one obligatory remote kill-switch arrangement. ^v10
- A neutral host and mutual controls can reduce bilateral custody concerns, but the host can still seize a facility. The report judges the necessary security to have no publicly known robust solution at publication (§3.6.1, pp.84–85). Confidentiality protection therefore moves substantial assurance work into mutually verifiable physical and cyber security. ^v11
- Distributed licensing can remove a single controller, but consensus gives every key holder a veto and makes each key location a possible service-denial point. The authors therefore urge considering other voting rules (§3.6.2, p.87). Multiparty control changes the trust structure; it does not automatically improve availability or remove coercion risks. ^v12

## 2026-10-17 — codex-1 — gpt-6: use-control comparison and its limits

**Provenance of addition.** Read §§2.5.1–2.5.2, printed pp.58–59 (PDF pp.59–60), in the archived full text; a delegated reader independently checked the original PDF footnote. Existing topics retained.

### Additional Facts

- Footnote 192 explicitly says "many nuclear weapons have permissive action links, which prevent them from being used by unauthorized people" (printed p.59). As of July 2025; original comparison in an AI verification analysis, not new nuclear evidence. Its proposed AI counterparts refuse operation or destroy themselves on noncompliant requests; the cited original is Petrie et al.'s August 23, 2024 interim FlexHEG report, not read here. ^f11

### Additional Views

- Harack and colleagues link physical seizure controls to political enforcement requirements, while arguing that verification stacks themselves require mutual verification and ongoing monitoring for circumvention (§§2.5.1–2.5.2, pp.58–59). Their PAL example supplies a possible design pattern, without a demonstrated AI tamper-resistance result. ^v13

**Related sources.** FlexHEG is the existing shared home for the cited research line; no duplicate created. [[The Rival AI Deployment Problem - a Pre-deployment Agreement]] explicitly distinguishes computation startup from stopping it in progress.
