---
type: source
kind: standard
title: "Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile"
author: ["Nelson, Alex", "Rekhi, Sanjay", "Souppaya, Murugiah", "Scarfone, Karen"]
issued: 2025-04-03
publisher: "National Institute of Standards and Technology (U.S.)"
link: "http://dx.doi.org/10.6028/NIST.SP.800-61r3"
doi: "10.6028/NIST.SP.800-61r3"
report-number: "NIST SP 800-61r3"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Rogue AI incident response planning","Detection to verified stop in AI agent incidents","Revoking and stopping AI agent workloads","Forensic preservation of GPU clusters and agent runtimes","Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile

**Provenance.** Official final NIST publication, found through AI response proposals. Read the lifecycle, roles, playbook discussion and containment/recovery controls in the [48-page PDF](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf). Bibliographic fields verified with `bib` on 2026-10-12 (claude-1 fulltext pass). `bib` returned the title cut off after the colon ("Incident response recommendations and considerations for cybersecurity risk management :"), so the full title printed on the publication is kept above. The publication's CSRC page is https://csrc.nist.gov/pubs/sp/800/61/r3/final. Full text of all 48 pages (Revision 3, April 2025; supersedes SP 800-61r2 of August 2012), made by the same pass: Incident Response Recommendations and Considerations for Cybersecurity Risk Management - NIST SP 800-61r3 - Full text. The publication "is not subject to copyright in the United States" (Authority section). Every quote below was rechecked against it; f1, f2, f3 and v1 were corrected for location or framing.

**Who is behind it.** NIST cybersecurity specialists and Scarfone Cybersecurity; general cybersecurity guidance, without a rogue-AI validation study.

## Facts

- Revision 3 organizes active response around "Detect, Respond, and Recover" (§2.1, printed p.5; also pp.1 and 10). April 2025; original framework. Preparation and improvement span the wider CSF. ^f1
- NIST describes what "most incident response policies include", among them "Roles, responsibilities, and authorities, such as which roles have the authority to confiscate, disconnect, or shut down technology assets" (§2.3, p.9). April 2025; a description of typical policy content, not a requirement. ^f2
- A "consideration" (RS.MI-01.C1, Table 3, p.32) suggests configuring technologies to perform some containment automatically, "like quarantining malware, transferring a compromised endpoint to an isolated remediation network, or halting the execution of an infected container". April 2025; original guidance, not measured effectiveness. ^f3

## Views

- NIST says "Procedures can be tested or exercised periodically to verify their accuracy and can be used to help train new personnel" (§2.3, p.9). As considerations rather than recommendations, it suggests authorizing "third parties (e.g., the organization’s internet service providers and cloud service providers) to automatically act to contain certain types of incidents (e.g., large-scale DDoS attacks)" and, likewise, to eradicate them (RS.MI-01.C2 and RS.MI-02.C2, pp.32–33). The wording is permissive; confidence is not quantified. ^v1

## Summary

This is the current general incident-response baseline behind a NIST-modeled AI playbook. It covers decision authority, prioritization, communications, exercises, containment, eradication and recovery. It permits tailoring and points to CISA's operational playbooks.

**Library interpretation.** An AI-specific adaptation can use these existing process elements while testing different failure mechanisms. The distinction between containing a run and eradicating its footholds is particularly consequential when an agent can create jobs, credentials or staging locations. A stop command is not itself evidence that every descendant has stopped. Compare [[GDM AI Control Roadmap]] for proposed inventory and recursive-shutdown controls, and [[OpenAI - Hugging Face Incident Technical Report]] for the actual overlooked-checkpoint problem.

A corresponding exercise would test those transitions with a seeded incident and record what responders actually found and stopped. Those are this lane's suggested uses of the standard, not claims that NIST has specified a rogue-AI procedure.

## Key numbers

- Three active-response CSF functions (§2.1; ^f1) out of six CSF 2.0 Functions; the other three cover preparation (§2.1, p.5).
- The Community Profile runs as Table 2 (pp.11–23) and Table 3 (pp.23–35) in a 48-page PDF. It uses three priority levels, High, Medium and Low (§3, p.10).
- Example containment durations: "an emergency workaround that must be removed within hours, a temporary workaround to be removed within two weeks, or a permanent solution" (RS.MI N1, p.32).
- No rogue-inference compute threshold or AI detector performance supplied.

## Methods and limits

A consensus guidance/profile document. Publication establishes a baseline; it does not establish adoption or AI-specific effectiveness.

## Inventory and eradication verification — codex-1, 2026-10-12

**Provenance of addition.** Read the library's full text, Table 2 pp.15–16 and Table 3 pp.33–34; these are additions from the current complete-stop question.

- Inventory recommendations cover internal/external hardware, software, systems and supplier services: "current and automatically updated inventories" (ID.AM-01/02/04, pp.15–16). April 2025; original guidance. ^f4
- Eradication starts with "Identify all affected hosts and services" (RS.MI-02.R1, p.33). April 2025; original recommendation, not a demonstrated completeness test. ^f5
- Recovery checks include "Check restored assets for indicators of compromise" (RC.RP-05.R1, p.34); backup integrity is checked before use (RC.RP-03). April 2025; original guidance. ^f6

**Library assessment.** These controls provide the scope and recovery baseline for a stop audit. An organization still has to demonstrate that its inventory includes transient execution and external providers, and that restoration did not reintroduce persistence. NIST supplies no measured complete AI-agent shutdown.

## Evidence preservation and response tradeoffs — codex-1, 2026-10-12

**Provenance of addition.** Read official PDF Table 3, printed pp.28–29, during GPU-cluster and agent-runtime forensic research.

- NIST recommends "Collect and retain evidence" under organizational preservation procedures and retention policies (RS.AN-07.R1, p.29). April 2025; original guidance, not observed adoption. ^f7
- The profile requires documentation of response activity: "Actions performed during an investigation are recorded" (RS.AN-06, p.29). April 2025; original CSF element, with protected integrity and provenance. ^f8
- NIST recommends balancing rapid recovery with observation and thorough investigation (RS.MA-03.R3/N1, p.28). It acknowledges "trade-offs"; confidence is not quantified. ^v2

**Library interpretation.** These controls support an evidence-preservation objective and a record of the collector's own changes. They do not specify GPU memory acquisition or prove that containment can preserve every evidence class.

## Dependency and incident-scope validation — 2026-10-16, codex-2, gpt-6

**Provenance of addition.** Read the existing complete final-publication full text, Table 2 printed p.16 and Table 3 pp.26, 29–30. These clauses add precise scope-validation detail without duplicating the previous identify-all-hosts material.

- ID.AM-03 concerns maintaining authorized communications and "internal and external network data flows"; a consideration proposes automation and zero trust architectures for maintaining these representations (p.16). April 2025; original standard guidance, not an accuracy result. ^f9
- DE.AE-04 recommends automated/manual scope estimates and then to "review and refine the estimates" (p.26). April 2025; original recommendation, without a quantitative coverage or convergence criterion. ^f10
- RS.AN-08 recommends looking for compromise, persistence and other incident signs on known targeted assets and "other potential targets" (p.29). It warns that superficial scoping may let the incident "continue indefinitely on other targets" outside organizational knowledge/monitoring (p.30). April 2025; original validation requirement and rationale. ^f11

**Limits for this item.** The final standard requires broader searching and iterative validation; it does not publish a ground-truth inventory, dependency precision/recall, time-to-complete scope, or proof of absent dormant access. Its April 2025 revision supersedes the August 2012 revision; no second note was created for the older edition. This bears on rapid dependency assessment and containment-scope checking in AI infrastructure security.
