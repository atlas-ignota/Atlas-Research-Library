---
type: source
kind: post
title: "Minimum Conditions for Embedding Evaluators"
author: ["AI Evaluator Forum","Signatories in their personal capacity"]
issued: 2026-09-18
publisher: "AI Evaluator Forum"
link: "https://aievaluatorforum.org/initiatives/embedded-evaluation-letter"
accessed: 2026-10-12
tier: 2
areas: ["AI security and control"]
topics: ["Frontier developer decision powers and external constraints","Embedded AI evaluations and evaluator stop powers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Minimum Conditions for Embedding Evaluators

**Provenance.** Public letter, updated September 23, 2026. A parallel reader and this lane read the full substantive letter and signatory disclaimer; found from the lane's lead and [[Embedded Assessments for Frontier AI]].

**Who is behind it.** The Forum convenes evaluators and researchers; signatories include evaluation providers who could benefit from funded access. The page lists academic, policy and industry affiliations for identification, without making those institutions endorsers. Advocacy, rather than a lab's contractual acceptance.

## Facts

- The page identifies 200+ signatories and says they sign in their "personal capacity" (heading and signatory disclaimer). As of the September 23 update, accessed October 12; original letter, no independent count. ^f1

## Views

- The signatories propose "full editorial control", diverse evaluators, protected funding and litigation safeguards (conditions 1–4); they reason these support credible independent scrutiny. No quantitative confidence is stated. ^v1
- They seek "prompt and unfiltered communication" with boards and privileged oversight bodies, plus employee-equivalent access to relevant systems, people and facilities with sensitive third-party-data exceptions (conditions 3, 5). As of September 2026; proposed terms. ^v2

## Summary

The letter supplies a candidate set of protections for embedded evaluators. Its central demand is that the developer cannot quietly control what an evaluator investigates or concludes. Independence encompasses governance, commercial relationships, payment incentives, editorial rights and protection against retaliation. Access is intended to reach internal systems and personnel rather than ending at a model API.

For this lane's question, the key distinction is between observing a problem, escalating it and executing a stop. **This lane's interpretation:** privileged access could let an evaluator obtain evidence of a dangerous run, and board communication could bring that evidence to a decision maker. Neither entitlement, by itself, assigns authority to cancel inference, kill a vendor's tool process or suspend a lab's deployment. A review contract could grant those additional powers, but the letter is not evidence that one has done so.

Record the observer's access, designated recipient, actionable trigger, execution control and cessation evidence separately. The hosted controls in [[Claude Managed Agents - Workflow runs and interruption]] illustrate why the final step needs its own specification. The letter is valuable as an independence benchmark; it cannot resolve the missing Irregular contracts.

## Key numbers

- Five proposed conditions; 200+ signatories reported by the page (^f1, conditions 1–5).

## Methods and limits

An advocacy letter, without a study, implemented control test or executed agreement. It names no incident-reporting deadline, severity threshold, compulsory remediation or express halt power. Read alongside [[AEF-1 - Minimum Operating Conditions for Independent Third Party AI Evaluations]], a separate standard.
