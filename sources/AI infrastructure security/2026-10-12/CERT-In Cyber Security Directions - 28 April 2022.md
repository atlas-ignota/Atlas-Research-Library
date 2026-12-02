---
type: source
kind: legislation
title: "Directions under sub-section (6) of section 70B of the Information Technology Act, 2000 relating to information security practices, procedure, prevention, response and reporting of cyber incidents for Safe & Trusted Internet"
author: ["Indian Computer Emergency Response Team"]
issued: 2022-04-28
publisher: "Indian Computer Emergency Response Team"
link: "https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf"
report-number: "No. 20(3)/2022-CERT-In"
tier: 1
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Directions under sub-section (6) of section 70B of the Information Technology Act, 2000 relating to information security practices, procedure, prevention, response and reporting of cyber incidents for Safe & Trusted Internet

**Provenance.** Read operative directions, pp.2–4, and the [2022-06-27 enforcement extension](https://www.cert-in.org.in/PDF/CERT-In_directions_extension_MSMEs_and_validation_27.06.2022.pdf), p.2. AWS's current verification docs supplied the lead. Both editions/notices are linked here; CERT-In's current [directions index](https://www.cert-in.org.in/Directions70B.jsp) still publishes them. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the PDFs (directions pp. 2–3; 27 June 2022 extension notice p. 2); all quotes and locations match. The pass also gave the Key numbers their section and page locations. Full text: CERT-In Cyber Security Directions - 28 April 2022 - Full text.

**Who is behind it.** India's statutory cyber-incident authority, issuing mandatory directions under IT Act §70B(6). Government legal text, not a compliance-effectiveness study.

## Facts

- Cloud/data-centre/VPS/VPN providers must register "Validated names of subscribers/customers hiring the services" (§v(a), p.3), plus service purpose, address/contact, ownership and connection records, retained five years after cancellation. Issued 2022-04-28; original directions. ^f1
- Covered entities must report listed cyber incidents "within 6 hours" (§ii, p.2) and retain ICT logs 180 days (§iv, p.3). Same issuance; original duties. ^f2
- The validation-field extension became effective "25th September, 2022" (2022-06-27 notice, p.2). Original amending deadline, not a future proposal. ^f3

## Views

- CERT-In explains that missing readily available information impedes investigation and incident coordination (p.2). No measured agent-detection result. ^v1

## Summary

The directions create a concrete cloud-customer records obligation, independent of whether a workload trains a model. They require validated customer names and contacts, service purpose and ownership information, as well as rental and connection records. Cyber-incident reporting and rolling ICT logs provide separate investigative hooks. The June extension sets the later commencement for specified validation fields and MSMEs.

This is a useful exception to treating compute oversight as merely proposed. [[Manage accounts in India - AWS]] documents a current provider implementation requiring document/name checks before covered access, and identifies its India billing/contact scope. That implementation should not be silently generalized to every foreign cloud account or every inference endpoint.

The mechanism can make customer attribution and later investigation easier, but the directions do not create a distinct test for a model acting without a responsible person. A validated company or inherited cloud-account verification can remain valid while delegated use changes. Whether that continuation is detected is an empirical question.

An evaluation should track validated customer identity, current authorized controller, incident evidence, regulator/provider notification and verified resource termination separately. Records retained after cancellation help investigations; they do not certify that detection happened before harm or that every surviving compute dependency was stopped.

## Key numbers

- Five-year customer-record retention (§v, p.3); 180-day ICT logs (§iv, p.3); six-hour incident-reporting deadline (§ii, p.2) (^f1–^f2).
- Validation extension effective 2022-09-25 (2022-06-27 notice, p.2; ^f3).

## Methods and limits

Legal text plus current AWS implementation, not a complete Indian case-law/jurisdiction survey. The source does not expressly classify fixed LLM APIs. The full text of the 28 April 2022 directions is linked above. The 27 June 2022 extension was checked against its own PDF but is not reproduced.

## 2026-10-15 — codex-2 — gpt-6 (Codex)

**Provenance.** Read the retained official full text this session, pp.1–6, to check AI-specific reporting and response ownership. This adds to the existing work rather than duplicating it.

### Facts

- Annexure I(xx) explicitly covers "Attacks or malicious/ suspicious activities affecting systems/ servers/software/ applications related to Artificial Intelligence and Machine Learning" (p.6). As of the April 28, 2022 directions; original legal wording. This is AI-system cyber coverage, not all harmful AI behavior. ^f4
- Direction (ii) requires covered entities to report "within 6 hours" of noticing or being notified (p.2), with a designated contact under (iii). Original requirements, same edition. ^f5
- When ordered for cyber response/protection, covered providers and businesses must "take action or provide information" or assistance; the order may require near-real-time information and a deadline (iii, p.3). Original directions invoking IT Act §70B, whose emergency/coordination functions are recited on pp.1–2. ^f6

### Views

- Library inference: CERT-In is a named national counterpart with binding cyber-response and information directions expressly reaching AI/ML systems. The text does not establish a universal AI-loss-of-control trigger, a specific national shutdown chain, or measured cessation. ^v2
