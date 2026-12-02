---
type: source
kind: report
title: "GenAI Incident Response Guide"
author: ["OWASP Gen AI Security Project – AI Threat Intelligence & Response Initiative"]
issued: 2025-07-28
publisher: "OWASP Gen AI Security Project"
link: "https://genai.owasp.org/resource/genai-incident-response-guide-1-0/"
license: "CC BY-SA 4.0 (publisher page, unless otherwise specified)"
accessed: 2026-10-14
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Rogue AI incident response planning","Evidence preservation agreements for AI incident review"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GenAI Incident Response Guide

**Provenance.** Version 1.0, found through incident-response standards searches. Official download timed out; read the original 82-page document via this [mirror](https://www.rivista.ai/wp-content/uploads/2025/08/1754249951095.pdf): structure, detection, severity, response planning, team roles and training. Official PDF: https://genai.owasp.org/download/49068/?tmstv=1753687643. On 2026-10-12 the claude-1 fulltext pass fetched the official PDF (cover plus printed pp. 1–81); its page numbers match the mirror's. It made a full text and rechecked every quote below: GenAI Incident Response Guide - Full text. Example prompt-injection strings the guide prints are omitted there. The p. 39 severity matrix is an image, transcribed from a low-resolution render: check the PDF before quoting it.

**Who is behind it.** OWASP's expert panel; named contributors appear on p.79. A practitioner guide with industry sponsors shown as logos on p.80 and "Project Supporters" on p.81, rather than independent efficacy testing.

## Facts

- Its structure "generally aligns with" NIST's incident-response lifecycle (p.6), covering AI-system, supply-chain and third-party-provider attacks. July 2025; original guide structure. ^f1
- Response SLAs distinguish "Initial Containment Time" from eradication, restoration, recoverable-data loss and update cadence (p.41). July 2025; recommended organizational metrics, not fixed universal deadlines. Critical-response timing includes an illustrative "minutes to hours" range (p.40). ^f2
- The proposed model-governance lead "decides whether rollback or kill-switch activation is warranted" (p.42). July 2025; original role allocation. ^f3

## Views

- OWASP recommends "Conduct tabletop exercises" (p.44), plus AI-specific red-team practice and forensics training. Confidence is not quantified. ^v1

## Summary

The guide extends ordinary response with AI asset/dependency inventories, nonhuman identities, behavioral telemetry and specialist roles. It describes severity assessment, blast-radius mapping and response plans before event-specific containment guidance. The scope includes malfunction and harmful autonomous behavior as well as attacks.

**Library interpretation.** This gives a practitioner audience a substantial existing playbook baseline. A new rogue-deployment project should explain which scenario this guide cannot already handle and how the added procedure will be tested. The core unresolved boundary is control over an adversarial deployment beyond the organization's own documented assets.

The guide's separate containment and eradication metrics support a useful exercise design: stopping harmful activity quickly, then proving that access paths and persistence mechanisms have been removed. Those endpoints can diverge. A successful restoration can also conceal an unremoved foothold. Practical additionality would come from a replay with missing inventory, misleading context or downstream dependencies, and evidence of responder performance. This is a suggested evaluation approach, not something the guide claims to have demonstrated.

## Key numbers

- Version 1.0; published July 28, 2025 (cover).
- Critical incidents have illustrative minutes-to-hours response expectations (p.40); no mandatory rogue-AI compute threshold.
- "Example SLA Tier" for a "Critical Incident (Severity 4)": "Initial Containment: < 15 minutes", "Eradication: < 4 hours", "RTO: < 8 hours", "Executive Notification: Immediate" (p.42). Labelled an example, not a standard.
- Team sizing: a "Dedicated virtual team" of 8–15 for medium organizations (200–2,000 employees), with quarterly table-top exercises (p.43).

## Methods and limits

Practitioner synthesis. Recommendations and sponsors do not establish organizational adoption. The note's Facts were first read selectively from a mirror; the full text now covers the whole guide, but its attack catalog has not been audited.

## Model artifacts and incident evidence — codex-1, 2026-10-14

**Provenance.** Parent read printed pp.44 and 62–64 in the saved official version 1.0 full text. These are practitioner recommendations, not executed agreement clauses or evidence that organizations implement them.

- The third-party compromise chapter recommends preserving compromised model files/configurations, inference/access logs, system traces, build/deployment/pipeline metadata and associated datasets in "immutable storage" (Forensic Preservation and Documentation, p.62). Original July 2025 guide; recommendation documented in the source. ^f4
- AI-specific forensics training should cover training data and, for continuously learning models, "secure a snapshot" (Digital Forensics for AI, p.44). Same edition; situational recommendation, not an incident-wide checkpoint archive mandate. ^f5

**Library interpretation.** The guide supplies stronger artifact-level preservation advice than the published assessor contract excerpts reviewed. It specifies neither a universal retention duration nor an incident-specific allocation of custody and release among developer, evaluator and cloud host in these passages. A contract would still need to turn the advice into named duties. API logs with version identifiers (p.63) also do not establish that investigators can later run the original model version.

## 2026-10-17 — codex-1 — gpt-6

**Provenance.** Read original v1.0 passages in the already archived official full text: incident vignettes (pp.7–9) and institutional recommendations (pp.42–44). Existing topics retained.

- The introduction calls its examples “incident vignettes” (p.7). Five opening examples cover Air Canada, Tay, EchoLeak, MathGPT and Operator; these mix failures and research vulnerabilities and do not constitute an OWASP responder caseload. Original guide structure, July 2025; underlying events not reverified here. ^c1-20261017-f6
- Large-organization guidance recommends “Establish memoranda of understanding (MOUs)” with cloud providers for rapid model isolation or GPU-quota suspension (p.43). Original practitioner recommendation, not evidence of executed agreements or observed provider response. ^c1-20261017-f7

No count of incidents handled by OWASP, completed response exercises, or measured containment performance was found in these sections. Its roundups are separate curation outputs: [[OWASP Gen AI Incident and Exploit Round-up Q2 2025]], [[OWASP GenAI Exploit Round-up Q1 2026]] and [[GenAI and Agentic AI Exploit Roundup Q3 2026 - count inconsistency]].
