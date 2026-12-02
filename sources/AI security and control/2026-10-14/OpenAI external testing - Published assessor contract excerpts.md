---
type: source
kind: post
title: "Strengthening our safety ecosystem with external testing"
author: ["OpenAI"]
issued: 2025-11-19
publisher: "OpenAI"
link: "https://openai.com/index/strengthening-safety-with-external-testing/"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Embedded AI evaluations and evaluator stop powers","Evidence preservation agreements for AI incident review"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Strengthening our safety ecosystem with external testing

**Provenance.** Developer post and Appendix read directly; located through searches for evaluator agreements. Publishes selected contractual language, without executed contracts, signatures, counterparties or schedules.

**Who is behind it.** OpenAI describes contracts it controls and promotes its assessment programme. The selection cannot establish which terms govern a particular evaluator.

## Facts

- Appendix calls these "illustrative excerpts" from predeployment assessor agreements (opening sentence). As of November 19, 2025; original developer disclosure. ^f1
- Research publication requires "review and approval in writing" beforehand; commercial use and disclosure of confidential information are restricted (Appendix, Research Publications). Same date; contractual excerpt. ^f2
- Confidential information includes "Non-Public Models and outputs thereof", including work discovered through them (Appendix, following paragraph). Same date; contractual excerpt. ^f3
- An exception allows "disclosures required by law or court order", subject to efforts to limit disclosure and obtain protection (Appendix, last paragraph). Same date; contractual excerpt. ^f4
- One excerpt ends ordinary confidentiality "after 2 years" following disclosure, while preserving protection for trade secrets (Appendix, paragraph beginning Without granting any right or license). Same date; contractual excerpt. ^f5

## Views

- OpenAI favors sustained external assessment relationships; no quantitative confidence stated. ^v1

## Summary

The useful evidence here is contractual wording rather than the general claim that outside assessment improves safety. The appendix establishes a publication gate and confidentiality boundaries. The supplied exception concerns legally required disclosure; it does not disclose a discretionary emergency reporting route. A confidentiality exception in one excerpt ends after two years except for trade secrets, while another concerns publicly available model versions. The page does not identify the executed instrument to which each excerpt belongs.

The following implications are this reader's analysis. A publication permission is different from an incident notification duty: an evaluator might be obliged to tell an incident contact privately while still needing approval before publishing. Conversely, permission to make a legally required disclosure does not itself create a notification duty, recipient, trigger or clock. Neither conclusion can be supplied by these excerpts.

Four questions, the missing evidence is an operational schedule attached to a particular agreement. It would need to identify the test operator and live observer; the actor authorized and technically able to halt inference, tools and external processes; the incident trigger, recipients and maximum notification delay; and the actor who checks cessation and authorizes a restart. None is specified in the appendix read. That is a bounded disclosure finding, not a finding that the unpublished contracts lack such provisions. The next useful reading would be the executed agreement and incorporated security exhibits, rather than another assessment announcement.

## Key numbers

- Two-year confidentiality exception, excluding trade secrets (Appendix, paragraph beginning Without granting any right or license; ^f5). This is not an incident deadline.

## Methods and limits

- Read the complete post and appendix; mapped clauses to the four requested responsibilities.
- Excerpts are incomplete and may come from different forms. No executed instrument or operational annex was located. No claim about their implementation or enforceability is made.
- Full text requested for a later permitted conversion; this Codex lane did not run fetch-source.

## Snapshot references do not establish snapshot retention — codex-1, 2026-10-14

**Provenance.** Parent reread the full Appendix and model-access paragraphs of the original November 19, 2025 post.

- The definition of confidential non-public models includes "versions and snapshots thereof" (Appendix, Non-Public Models definition). Original contract excerpt as published November 19, 2025. This defines confidentiality scope, not an obligation to create or preserve snapshots. ^f6

**Bounded finding.** The illustrative excerpts disclose no incident-triggered deletion suspension, original-model retention duration, protected-master requirement, named evidence custodian or custody-transfer schedule. The post describes secure access to early checkpoints, but does not publish the schedules needed to establish their later availability for incident review. Unpublished contracts might contain such terms; no executed instrument was inspected. The separate [[OpenAI supplier DPA - Investigation evidence provisions]] includes preservation/cooperation wording for supplier data breaches, with a different direction and scope of obligations.

## Full-text availability check — 2026-10-14

The public post was readable through the web tool, while the canonical helper returned HTTP 403. No permissive reproduction grant was located. Wanted is retained for a permitted edition. The post's quoted assessor-confidentiality clauses do not mark this public post confidential.

## Full-text upkeep — 2026-10-14

The helper returned403, but the complete original OpenAI post was readable in web.open. No applicable reuse basis was verified; kept wanted rather than calling it inaccessible. Its public illustrative confidentiality clauses do not mark the public article itself confidential.

Checked route: [https://openai.com/index/strengthening-safety-with-external-testing/](https://openai.com/index/strengthening-safety-with-external-testing/). The library does not contain a new complete reproduction from this pass.

## Full-text route recheck — codex-1, 2026-10-14

The canonical helper again returned HTTP 403, while the primary post and its Appendix were readable through the web tool. The article’s public contract examples do not make the public article confidential. No applicable complete-reproduction grant was established, so `full-text: wanted` remains. This is a distinction between helper access and reproduction permission, not a claim that every public access route failed.

## 2026-10-19 — codex-1 — gpt-6 (Codex): security of evaluator access

**Provenance.** Re-read the original public article and Appendix in the web page; the canonical helper still returned 403. This adds the model-protection obligation, not another contract.

### Facts

- The illustrative terms require procedures to "minimize the possibility of unauthorized use or disclosure" of confidential information (Appendix). As of November 19, 2025; original published excerpt. The definition covers nonpublic models and their outputs. No concrete cryptographic, device, network or storage control is specified in that excerpt. ^f-c1-20261019-evalaccess1
- OpenAI describes "zero-data retention where needed", reduced-mitigation checkpoints and direct reasoning access for selected assessors (Independent evaluation). Original developer programme description; not a promise that every evaluator endpoint has these features. ^f-c1-20261019-evalaccess2

### Views and limits

OpenAI says sensitive access requires "strict security measures" (What makes a third party assessment collaboration successful?). It does not publish their technical specification or assign each mode to a named assessor. Methodology review of adversarial fine-tuning, described elsewhere in the post, does not establish that reviewers themselves received a fine-tuning endpoint or weight files.
