---
type: source
kind: paper
title: "Testing and Evaluation of Agentic AI Systems In Military Command and Control"
author: ["Richard, Ulysse", "Frase, Heather", "Cao, Sarah", "Cooke, Di", "Kwon, Sebastian", "Tan, Adrianna"]
issued: 2026-08-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.20597"
arxiv: "2608.20597"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons", "AI security and control", "AI policy and governance"]
topics: ["Military AI decision support and human control"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Testing and Evaluation of Agentic AI Systems In Military Command and Control

**Provenance.**
- An arXiv preprint (cs.SE), v1 of 20 August 2026 and the only version as of reading. It is 57 pages and is marked "Preprint." There is no peer-reviewed version.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer used `fetch-source` to read the arXiv abstract page and the PDF: the executive summary, contribution statement, acknowledgements, AI-use statement and §§1–6. The reference list was skimmed, and Appendix A was not read.
- All four of the draft's quotes were checked and all held. The draft's "Twelve expert interviews" is reworded to the paper's "A dozen".
- Lowered from tier 1 to 2: an unreviewed research-cohort preprint whose analysis is conceptual, with no empirical testing.

**Who is behind it.**
- Ulysse Richard (corresponding author), Sarah Cao, Di Cooke, Sebastian Kwon and Adrianna Tan are affiliated with Arcadia Impact's AI Governance Taskforce. Their second affiliations are, respectively, the University of Oxford, King's College London, the Atlantic Council and Future Ethics Lab. Heather Frase is affiliated with Veraitech.
- "This research was conducted as part of the AI Governance Taskforce at Arcadia Impact, Summer 2026 cohort" (Acknowledgements). No funding or competing-interest statement was seen.
- AI-use statement: language models helped "scan scientific databases, conduct exploratory reviews and syntheses, and perform supplementary searches". They also helped organise extracted data and edit prose. The authors say they verified all AI-assisted output.
- The 240-practice dataset is "available from the corresponding author on reasonable request" (Executive Summary, footnote 3). The interviews are non-attributable.
- The stance is safety- and governance-oriented.

## Facts

- **Evidence base.** "We screened 26 documents addressing the testing, assurance, or certification of AI-enabled or autonomous systems, focusing on US, UK, and NATO practice. From these, we extracted 240 practices across eight evaluation dimensions and three lifecycle stages." A practice was counted when a source described "a distinct test or evaluation activity" (§3, Evidence base). These are documented practices, not experiments. ^f1
- **Interviews.** "A dozen expert interviews, each lasting 30 to 60 minutes, were conducted between July and August 2026". Participants were selected "based on the authors’ personal relationships" (§3). This is a convenience sample, used to inform and qualify the literature findings. ^f2
- **Supervisability not assessed.** The paper groups eight assumptions into four clusters: specifiability, stability, composability and supervisability. Its ten assurance claims cover only the first three. "Evidencing supervisability rests on human-subjects methods that are not included in the T&E corpus reviewed here" (§1.3; Abstract). ^f3
- **No empirical testing.** The strain on established methods "is primarily inferred from the properties and methods, as most relevant literature predates agentic deployment and no empirical testing has been conducted" (§3, Limitations). "Many of the candidate approaches discussed in §5 remain at the preprint stage" (§6). The five C2 scenarios and eight vignettes are illustrations, not observed incidents. ^f4
- **Motivating event.** The paper reports that in June 2026 the US Department of War "launched “Agent Network,” a capability that will leverage artificial intelligence (AI) agents to continuously scan defense intelligence and operational systems and present commanders with options". The announcement committed to “rigorous testing, operational evaluation and oversight” (§1). This repeats a Department of War announcement, which was not read here. ^f5
- **Model-level evidence cited.** The authors cite the July 2026 disclosures by OpenAI and Anthropic of failures in their evaluation programmes as "symptoms of a broader diagnosis" that evaluation practice is ad hoc (§1.1). See [[OpenAI and Hugging Face partner to address security incident during model evaluation]] and [[Investigating three real-world incidents in our cybersecurity evaluations]]. ^f6
- **Diagnosis tools have limits.** Trajectory tracing captures which actions and state items were involved, but "they do not conclude which of those items produced an observed change in behavior". Record-and-replay "demonstrates reproducibility of the recorded configuration, not of the deployed system as a whole" (§5.2.2). ^f7

## Views

- **The authors: the argument is the weak link.** "test results may satisfy process requirements, but they do not warrant the inference from tested to fielded behavior". Still, "narrower claims remain recoverable in principle, contingent on mature methods: bounded mission envelopes, trajectory-grounded correctness, executable runtime constraints, and characterized run-to-run variance" (arXiv abstract). ^v1
- **The authors: fielding as a continuing decision.** "Part of the evidentiary burden shifts into deployment, making the determination to field a continuing act." Residual uncertainty "can be governed through defined expiry conditions and assigned ownership" (arXiv abstract). Proposed triggers include behaviour-triggered re-accreditation, modelled on aviation and nuclear power (§5.2.3). ^v2
- **The authors: an operator's presence is not oversight.** "“human oversight” should not be treated as a binary property satisfied by keeping a person nominally in the loop" (§4.4). "Until these criteria exist, the second of those commitments rests on the presence of an operator rather than on evidence that oversight is exercised" (§6). ^v3
- **The authors: correlated failure across suppliers.** "Fleets built on one or two foundation models can fail together, for the same reason, in ways that single-system testing cannot demonstrate" (§5.3.1). The argument draws on Reid et al. (2025) and Bommasani et al. (2022). They recommend supplier diversity in procurement. ^v4
- **The authors: model-based judges.** "The judge is an evaluation instrument that requires validation, and its assessments are better suited to exploration and triage than to certification" (§5.1.2). ^v5

## Summary

The paper asks how much confidence current testing and evaluation (T&E) can justify for agentic AI in military command and control (C2), and how to handle the remainder. Its frame is the assurance case: claims, evidence and an argument linking them. The authors reviewed 26 public US, UK and NATO documents, extracted 240 T&E practices, and added about a dozen informal expert interviews.

From this they derive eight assumptions that established methods make about the system under test. They group them as specifiability (bounded behaviour, specifiable inputs, a fixed integration surface), stability (repeatable trials, current evidence, a stable objective), composability, and supervisability. Seven agentic properties, including persistent memory, runtime tool expansion, accumulating non-determinism and multi-agent delegation, weaken all eight. The central claim is that the evidence itself may be fine but the inference from the tested article to the fielded one fails: an agent with retained state is not the same article a week later, even with no declared change.

For three clusters they propose ten narrower claims and survey candidate methods. These include declared mission envelopes, trajectory-level oracles, runtime constraint checking, repeated-run variance baselines, behavioural drift monitoring, provenance tracing, replay, memory fuzzing, assembly-level red-teaming and fault injection. Each comes with stated limits. What cannot be evidenced should be governed through expiry conditions, named ownership and re-accreditation triggers. Supervisability, the cluster closest to "meaningful human control", is identified but explicitly not assessed.

The paper is a useful checklist for scrutinising claims that a military agent has been "rigorously tested" with "human oversight". It also links C2 assurance to the 2026 frontier-lab evaluation incidents. Its limits are clear: it is unreviewed, rests on public documents and a convenience sample of interviews, involves no testing, and leans on many recent preprints.

## Key numbers

- 26 documents screened and 240 practices extracted, across 8 evaluation dimensions and 3 lifecycle stages (§3).
- About 12 interviews ("a dozen") of 30–60 minutes, July–August 2026 (§3).
- 7 agentic properties, 8 assumptions in 4 clusters, 10 assurance claims covering 3 clusters, 5 C2 scenarios and 8 vignettes (Executive Summary; Figure 1).

## Methods and limits

- **Public documents only.** The corpus is public US, UK and NATO material. Classified and tacit practice may already close some gaps; the authors say findings are "a statement about the documented record" (§3, Limitations).
- **Convenience interviews.** Interviewees were chosen through personal relationships and are not attributed. One footnote relies on "one interviewee" (§5.2.2).
- **Language-model-assisted review.** Language models assisted the literature review and synthesis, and the dataset has not been published.
- **No testing.** The mechanisms are inferred rather than tested, and many cited methods are 2025–2026 preprints untested under C2 conditions (§6).
- **Supervisability left open.** Human oversight is named as the largest gap but not analysed (§6).
- **Not peer reviewed.** This is a single arXiv version.
