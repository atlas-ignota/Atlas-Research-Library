---
type: "source"
kind: "report"
title: "Comments of ACT on AI Data Center Security Analysis: A High-Performance Computing (HPC) Driven Approach, NIST SP 800-239 ipd"
author: ["Scarpelli, Brian","Gregor, Chapin","Sankararaman, Kedharnath","Association for Competitive Technology"]
issued: "2026-09-24"
publisher: "Association for Competitive Technology"
link: "https://actonline.org/wp-content/uploads/2026/09/ACT-Comments-re-NIST-SP-800-239-AI-Data-Center-Security-24-Sep-2026.pdf"
tier: 1
accessed: "2026-10-19"
areas: ["AI infrastructure security"]
topics: ["AI datacentre security standards and implementation ownership"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ACT comments on NIST SP 800-239

**Provenance.** Five-page comment letter read in full from the signatories' own posted PDF. [Posting page](https://actonline.org/post/comments-of-act-on-ai-data-center-security-analysis-a-high-performance-computing-hpc-driven-approach-nist-sp-800-239-ipd/) is also dated September 24, 2026. Found through exact publication-number/comment searches. This is a submitter-published version, not a NIST docket or agency response. Full text: ACT comments on NIST SP 800-239 - September 2026 - Full text.

**Who is behind it.** ACT describes itself as a nonprofit trade association for small technology developers, including tenants and suppliers of data-centre security tools (p.1). Scarpelli is Senior Global Policy Counsel; Gregor is Global Policy Counsel; Sankararaman is Policy Counsel (p.5). This is stakeholder advocacy for workable and proportionate obligations, with an interest in limiting compliance burdens and keeping procurement open to smaller firms. No independent security experiment or facility audit is reported.

## Facts

- The letter states "Submitted by email to sp800-239-comments@nist.gov" (p.1) and is dated September 24, 2026, before the September 25 deadline on NIST's [publication page](https://csrc.nist.gov/pubs/sp/800/239/ipd). Original submitter account as of September 24; no NIST receipt, acceptance or disposition was recovered. ^f1
- ACT identifies the scope boundary: "supply chain assurance, which the draft leaves to a correlative initiative" (p.5, comment 4). September 24, 2026; repeats SP 800-239's scope statement, already read in [[NIST SP 800-239 draft - AI data center security computing environment]], and does not name that initiative's agency owner. ^f2

## Views

- ACT asks that "each recommendation identifies the party to which it is addressed" (p.2, comment 1). It proposes operator responsibility for the facility, shared hardware/firmware, orchestration and access layer; model-owner responsibility for weights and release; tenant responsibility for its application, data and accounts (pp.2–3). Reasoning: small tenants cannot inspect rented firmware or verify cross-tenant isolation, and need trustworthy operator information. No confidence level is supplied. ^v1
- ACT proposes "logging metadata by default" (p.4, comment 2), with scoped, time-limited and restricted content capture where warranted. It argues full prompt/response retention creates an additional sensitive-data target, conflicts with isolation goals and imposes costs (pp.3–4). This is a recommendation, not measured equivalence of metadata and content-based detection. ^v2
- ACT recommends authorization outcomes, signed artifacts, version pinning, policy checks and rollback, reserving human approval for changes whose impact warrants it (p.4, comment 3). It places the approval decision with the model owner and enabling permissions/versioning with the operator. The argument concerns frequent releases and small staffing complements; no field validation is provided. ^v3
- For the excluded supply-chain domain, ACT asks that assurance obligations be "scaled to the risk a component presents" (p.5, comment 4), arguing that smaller security suppliers should be able to demonstrate integrity without a large vendor's compliance programme. This is a stakeholder proposal for the future initiative, not its adopted rule. ^v4

## Summary

ACT's comment letter directly addresses two ownership problems: who controls each technical risk inside a shared AI data centre, and how assurance requirements should reach firms supplying its tools. The association supports the draft's threat analysis and voluntary framing, but argues that Section 4 does not consistently assign recommendations to the operator, model owner or tenant identified in Section 3.8. It proposes a shared-responsibility allocation based on what each party builds and operates, together with operator disclosures that tenants can rely on.

The letter also challenges undifferentiated logging and approval requirements. ACT accepts security logging's purpose while warning that retaining complete prompts and responses creates another sensitive data store. It favors routine metadata and narrowly justified content retention, with transparency and feasible tenant configuration. For model releases, it argues that an authorization objective can be met with signed artifacts, version controls, automated pipeline checks and rollback; human review should depend on impact and remain a model-owner decision.

The final comment explicitly reaches outside SP 800-239 to supply-chain assurance under the unnamed correlative initiative. ACT seeks obligations proportionate to component risk and outcomes that smaller suppliers can satisfy. The letter does not resolve government ownership of that initiative. Its value is as an actual publicly available stakeholder submission, including concrete alternative wording and responsibility allocation. It supplies no empirical cost estimates, adversarial results or proof that NIST adopted the requested changes.

## Key numbers

- September 24, 2026 letter and posting; four substantive comments across five pages.
- No measured compliance cost, security efficacy, facility count or adoption rate.

## Methods and limits

Policy and textual critique of the draft. Read all five pages; cited ACT frameworks were not separately reviewed. Submission status rests on the letter and ACT posting, not an agency receipt. This is one submission and does not establish the size or composition of the entire comment set.
