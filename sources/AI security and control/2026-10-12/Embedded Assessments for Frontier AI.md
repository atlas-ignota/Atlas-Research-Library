---
type: source
kind: paper
title: "Embedded Assessments for Frontier AI"
author: ["Charnock, Jacob", "Williams, Sophie", "Kara, Zaheed", "Anderljung, Markus", "Boria, Alejandro Tlaie", "Casper, Stephen", "Reuel, Anka", "Freund, Jonas"]
issued: 2026-09-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.25413"
arxiv: "2609.25413"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 1
areas: ["AI security and control", "AI policy and governance"]
topics: ["Embedded AI evaluations and evaluator stop powers"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Embedded Assessments for Frontier AI

**Provenance.** An arXiv preprint (v1, submitted 21 September 2026; "42 pages, 7 tables"), produced mainly at GovAI. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole main text from the arXiv PDF: executive summary, §§1–5, Table 5, the acknowledgements and the start of the appendix. The reference list, the full appendix table, and the METR reports and CEO statements the paper relies on were not opened here. Bibliographic fields come from `bib`; the arXiv metadata gives the fifth author as "Boria, Alejandro Tlaie" (the PDF prints "Alejandro Tlaie Boria"). Full text: Embedded Assessments for Frontier AI - Full text.

**Who is behind it.**
- Jacob Charnock, Sophie Williams, Zaheed Kara, Markus Anderljung and Jonas Freund (GovAI); Alejandro Tlaie Boria (Pour Demain); Stephen Casper (Harvard Kennedy School); Anka Reuel (Stanford University). The lead author's "Work completed as a seasonal fellow at GovAI".
- No funding or competing-interest statement appears. The acknowledgements thank nine readers, among them David Rein, the METR evaluator who ran the Anthropic pilot described below (see [[Red-Teaming Anthropic's Internal Agent Monitoring Systems]]).
- GovAI appears among the Survival and Flourishing Fund's 2026 main-round recommendations ([[SFF-2026 Main Round S-Process Recommendations Announcement]]).
- Stance: the paper argues for more third-party scrutiny. Its factual account of the two pilots and of CEO commitments repeats METR's reports and the CEOs' statements; it is not an independent record of them. Kara is also the author of [[Improving Frontier AI Incident Reporting Regimes]].

## Facts

- Commitments: "Recently, CEOs of frontier AI companies have committed to hosting embedded assessments" (Abstract). The paper reports that Dario Amodei said Anthropic is "unilaterally committing" to embedded evaluators, and that Sam Altman "subsequently committed to providing independent evaluators with employee-like access" (§1, p.7). As of September 2026. Repeats Amodei (2026) and Altman (2026); not read here. ^f1
- First pilot: "one METR staff member spent three weeks red-teaming a subset of Anthropic’s internal agent monitoring systems" (§1, p.6), in March 2026. METR found that Anthropic's internal monitoring "did not cover non-Claude Code traffic and missed subagent calls entirely" (§3.1.1, p.12). The paper adds that "Anthropic fixed a bug that left subagent calls unmonitored less than 24 hours after METR identified it" (fn. 34, p.31). Repeats METR's reports; see [[Red-Teaming Anthropic's Internal Agent Monitoring Systems]]. ^f2
- Second engagement: at OpenAI after the Hugging Face incident (July–August 2026), "evaluators could not query the model involved or directly access relevant infrastructure data" (§1, p.7). OpenAI agreed to two more onsite visits, so "the review lasted six days rather than the two initially planned" (§3.3, p.23). Repeats METR (2026a); see Brief independent investigation of agents’ behavior, reasoning and collaboration in the OpenAI - Hugging Face hacking incident. ^f3
- Disclosure limits of existing reports: the publication arrangements for that investigation "allowed OpenAI to redact any nonpublic information beyond the agreed description of the engagement’s scope and terms" (§3.6, p.30). ^f4
- No escalation route in the first pilot: "METR’s public report does not describe a formal escalation process that would have applied had Anthropic declined to remediate the identified vulnerabilities" (§3.7, p.31). ^f5
- Gap the paper leaves open: "Which criteria should trigger escalation is an important design question, but one we do not examine here" (fn. 36, p.31). ^f6
- Legal hook for the reporting cadence: the paper quotes California SB 53 § 22757.12(a)(4), which requires developers to "transmit to the Office of Emergency Services a summary of any assessment of catastrophic risk resulting from internal use of its frontier models every three months or pursuant to another reasonable schedule" (fn. 13, p.11). It notes that quarterly reporting "aligns with the default schedule in California’s SB 53" (fn. 40, p.34). The statute was not read here. ^f7

## Views

- **The authors: start now, with three areas at minimum.** "We recommend that frontier AI developers begin hosting embedded assessments now, covering at least three areas central to managing risks from internal AI use: internal agent monitoring, internal agent security controls and permissions, and model alignment" (Abstract). They reason that these areas are high priority after recent incidents, are tractable now, and cannot be judged without employee-like access. Overall, "we think the benefits of embedded assessments substantially outweigh the risks" (§2.2, p.11). ^v1
- **The authors: assessments should be continuous.** "Given the current rapid pace of progress in frontier AI capabilities, we think continuous assessments are likely already warranted" (§3.3, p.24). Periodic, flexible-duration reviews with event-triggered follow-up "should serve as an interim approach rather than an equivalent alternative" (Executive Summary, p.5). They concede that long proximity "could also create risks to evaluator independence" (§3.3, p.24). ^v2
- **The authors: access parity by default.** "Evaluators should have parity of access with internal staff conducting similar risk assessments or senior alignment researchers, as appropriate." Requests for more information "should be granted unless the developer has a specific reason for refusal, which it should share with the evaluator" (Table 5, p.33). ^v3
- **The authors: detailed public reports at least quarterly, with the evaluator in editorial control.** Developers get "a narrowly defined right to redact sensitive information", and evaluators "state whether any redactions are material to their conclusions" (Table 5, p.34). In their words, "the priority is not simply longer reports, but clearer commitments about what will be disclosed and guarantees that developers cannot block publication of evaluators’ findings" (§3.6, p.30). ^v4
- **The authors: tiered escalation.** Findings go to a designated senior safety employee (e.g. Anthropic's Responsible Scaling Officer). Serious or unresolved concerns go to the board or another oversight body, and in exceptional cases to a government body. They concede that "external escalation may be difficult to establish while embedded assessments remain voluntary" (§3.7, p.32). ^v5
- **The authors, following the AI Evaluator Forum: minimum independence terms.** Evaluators "should retain full editorial control, disclose and manage relevant conflicts of interest, and avoid significant commercial ties or outcome-contingent payments (or other rewards) from the developers they assess" (§3.5, p.28). ^v6

## Summary

The paper argues that pre-deployment testing through APIs cannot see the risks that arise inside frontier developers, where models now write code, run experiments and monitor other models with broad permissions. Its proposed remedy is "embedded assessments": independent evaluators with employee-like, usually onsite, access to internal systems, staff and documents, under physical and contractual security controls borrowed from bank supervision, nuclear inspection and SCIF practice.

It rests on two 2026 precedents, both reported by METR. In the first, a single METR staff member spent three weeks red-teaming Anthropic's internal agent monitoring and found real gaps. In the second, METR and Redwood spent six days at OpenAI investigating the Hugging Face incident, with no direct infrastructure access and no ability to query the model. The CEOs of Anthropic and OpenAI have since committed to hosting such assessments.

Section 3 works through seven design questions:
- scope (monitoring, agent permissions, alignment);
- information sources (infrastructure, personnel, documentation);
- duration (fixed, flexible, continuous);
- timing (ad hoc, periodic, event-based, unannounced);
- terms (access rights, security, independence, legal safe harbour);
- public disclosure (from nothing to detailed reports);
- escalation (from none up to a government body).

Each option is set out with its trade-offs. Section 4 turns these into a starting point: continuous assessment, access parity, pre-agreed terms, quarterly detailed reports with narrow redaction rights, a named senior employee accountable for the response, and escalation to the board. Later extensions are weight security, pacing commitments, government escalation and more evaluator capacity.

The paper is the most detailed design reference so far for what independent reviewers of AI developers should be able to see, publish and escalate. It bears directly on who may stop a model and on what reviewers' access and powers should be. Its weak points are the ones it names itself. It sets no escalation thresholds. It does not solve the shortage of independent evaluators. And voluntary hosting gives developers both an exit and an incentive to resist unannounced or government-facing scrutiny.

## Key numbers

- Seven design questions; three minimum assessment areas (Abstract).
- First pilot: one evaluator, three weeks, March 2026 (§1, p.6; §3.3, p.23).
- OpenAI investigation: six onsite days against two planned (§3.3, p.23).
- Anthropic fixed the unmonitored-subagent bug in under 24 hours (fn. 34, p.31).
- Reporting cadence: detailed public reports at least quarterly (Abstract; Table 5, p.34).

## Methods and limits

- This is design analysis built from two short pilots, CEO statements and analogies with other regulated sectors. There is no outcome evaluation, cost estimate or comparison of continuous against periodic assessment.
- Everything it says about the pilots comes second-hand from METR's reports. Both pilots were small (one evaluator; a six-day incident investigation).
- The paper does not examine escalation thresholds (fn. 36), and its government-escalation and unannounced-review options depend on developers' consent while participation is voluntary.
- It concentrates on internal AI use. Weight security and pacing verification are listed only in the appendix.
- There is no funding statement. The authors' organisation favours stronger third-party oversight, and the evaluation organisations that would do this work are among the paper's readers.
