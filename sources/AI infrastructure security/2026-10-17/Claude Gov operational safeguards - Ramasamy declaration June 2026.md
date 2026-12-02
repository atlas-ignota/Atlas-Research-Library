---
type: source
kind: testimony
title: "Declaration of Thiyagu Ramasamy"
author: ["Ramasamy, Thiyagu"]
issued: 2026-06-10
publisher: "U.S. District Court, Northern District of California; CourtListener RECAP"
link: "https://storage.courtlistener.com/recap/gov.uscourts.cand.465515/gov.uscourts.cand.465515.166.4.pdf"
report-number: "3:26-cv-01996-RFL, Document 166-4"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Declaration of Thiyagu Ramasamy

**Provenance.** Consolidated and supplemental declaration filed as Document 166-4 in Anthropic PBC v. U.S. Department of War, 3:26-cv-01996-RFL. Found through the August 27 order's citations. Read technical safeguards, deployment, testing, update and contractor sections (§§19–61), identity and execution; political/financial allegations are outside this note's scope. Page references below use ECF PDF pages, one higher than the declaration's numbered body pages.

**Who is behind it.** Anthropic's Head of Public Sector since January 2025; previously an AWS principal lead who implemented Claude for classified government customers (§1). Sworn company evidence submitted by the plaintiff to rebut government sabotage allegations, based on personal knowledge and company records (§2); not an independent audit or executed agreement.

## Facts

- The developer describes inference as third-party-cloud hosted even when integrated into a defense contractor's application: "Claude Gov is still hosted by third-party cloud providers" (§61, ECF p.18). As of 2026-06-10; original participant testimony. Contractor integration does not mean contractor-operated model inference. ^f1
- The cloud provider's monitoring classifier records prompt risk scores, "though not the text of the prompt itself" (§24, ECF p.8). Anthropic cannot access scores or control that classifier, and "no intervening" classifiers in Department deployments (same paragraph). Same date; original testimony, no exported logs or implementation supplied. ^f2
- Anthropic denies ongoing administrative control: "Anthropic does not engage in ongoing administration" (§22, ECF p.7); after delivery it cannot access, alter or shut down the enclave model. Same date; original testimony, covering the described Department deployments. ^f3
- Usage limits are contractual rather than remotely enforced: "contract-based but technically unenforceable limitations on use" (§27, ECF p.9). The declaration describes a June 2024 government addendum and January 2026 expansion to offensive cyber and certain intelligence collection (§26, ECF pp.8–9). Same date; participant description of addenda, not the addenda themselves. ^f4
- Model replacements need cloud and Department security approval; "Department components are free to continue using the prior version indefinitely" (§55, ECF p.16). Same date; original testimony. This is the described deployment/update process, not a universal claim that neural weights cannot be changed by a host. ^f5
- Cleared Anthropic employees have no ordinary operational-system access; access would require Department request and facilitation: "only for the limited purpose" of functions at the Department's direction (§57, ECF p.17). Same date; original testimony. ^f6

## Views

- Ramasamy argues that model training is Anthropic's practical technical influence before deployment; policy limits articulate safe use but cannot technically enforce it in these enclaves (§§22–27). Company assessment advanced in litigation; no probability estimate. ^v1
- He describes cloud/Department behavioral testing as rigorous and model replacements as separately reviewed (§§36–46, 53–55). These are descriptions of others' evaluations, not public evaluation results. ^v2

## Summary

The declaration separates three safety layers that launch announcements often group together. Anthropic retains predeployment training, including baseline alignment, context-specific refusals and embedded behavioral constraints. The cloud provider, rather than Anthropic, runs a limited runtime monitor: it assigns risk scores to prompts without retaining prompt text in that monitoring record. Anthropic neither receives the scores nor operates an intervening classifier. Contractual usage policies constitute a third layer, with government-specific permissions, but the witness says Anthropic has no technological means of enforcing them on operational systems.

For the described arrangement, model inference remains in a third-party classified cloud. A contractor can build an application around its API without gaining custody of an independently hosted model. New models pass cloud review and Department approval before installation, and the customer can retain the earlier model. Clearances enable discussions and feedback; they do not automatically grant runtime administration.

The source is unusually specific, but its evidentiary status matters: it is the vendor's sworn account, not a customer log, a contract exhibit, or an assessor report. The district court later treated its central technical account as undisputed, while a separate appellate decision accepted lack of remote control but reached a different procurement conclusion.

## Key numbers

- Two government-policy changes identified: June 2024 and January 2026 (§26); these are described editions, not independently inspected contract texts.
- No remote-stop latency, classifier accuracy or local log-retention duration is disclosed.

## Methods and limits

Sworn participant account; no container examination, live shutdown test, classifier code or signed security addendum. The model-replacement claim concerns Anthropic's access under this architecture. See [[Anthropic v Department of War - August 2026 summary judgment]] and [[Anthropic v Department of War - September 2026 DC Circuit opinion]] for judicial treatment.
