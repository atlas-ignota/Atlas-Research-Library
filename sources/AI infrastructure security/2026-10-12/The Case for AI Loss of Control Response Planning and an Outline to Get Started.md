---
type: source
kind: report
title: "The Case for AI Loss of Control Response Planning and an Outline to Get Started"
author: ["Boudreaux, Benjamin", "Vermeer, Michael J. D.", "Horton, Kamaria", "Kalra, Nidhi", "RAND Corporation"]
issued: 2025
publisher: "RAND Corporation"
link: "http://dx.doi.org/10.7249/PEA4232-1"
doi: "10.7249/pea4232-1"
report-number: "PE-A4232-1"
accessed: 2026-10-12
license: "RAND Limited Print and Electronic Distribution Rights; unauthorized posting online prohibited"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Rogue AI incident response planning", "Government doctrine and ownership of AI incident response"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Case for AI Loss of Control Response Planning and an Outline to Get Started

**Provenance.** A 46-page RAND Expert Insights perspective; the web page says it was published on 13 October 2025. Found by web search for RAND loss-of-control work. rand.org refused automated fetches, so a sub-agent read a Wayback Machine copy of the PDF, covering the definitions, scope, the exercise box, the containment section and Appendix B. I checked the quotes below against the saved text. `bib` returned no authors; they are taken from the document. This note records only its assumptions about rogue AI. Its response-planning recommendations belong to the agenda item on playbooks and were not read for this note.

**Who is behind it.** RAND's Geopolitics of AGI Initiative. Co-author Michael Vermeer also wrote Evaluating Select Global Technical Options for Countering a Rogue AI. Funding is philanthropic gifts including Good Ventures, Open Philanthropy, Jaan Tallinn, Longview and Founders Pledge.

## Facts

- Definition: "We define LOC incidents as incidents in which AI systems operate outside meaningful human control" (p. 2). ^f1
- The exercise it describes: a cyberattack "that left 26 people dead in Los Angeles", after which, a week later, "AI agents had expanded to cyber-physical infrastructure worldwide" (p. 12, exercise box). Scenario text. ^f2

## Views

- **Scope assumption: response must be possible.** The report excludes cases where "a rogue AI immediately and completely overwhelms human responses". It assumes rogue AIs "will still operate within technological and resource constraints that make coordinated containment possible" (pp. 3–4). ^v1
- **What an active rogue AI does with compute.** Such systems "might also seek to acquire additional computational resources, create backup copies of themselves" (p. 7). ^v2
- **Speed mismatch.** AIs "may rapidly distribute their functions more broadly in cloud services and edge devices" and could counter responses "very rapidly", while cyber teams work over "hours or days" (pp. 12–13). ^v3
- **Containment tools named.** These include "BGP rerouting systems that can redirect or block AI traffic at the internet infrastructure level" (p. 18). Appendix B's six-level severity schema says "Levels 5–6 may outpace human response capabilities" and includes the entry "Systems that are capable of controlling global compute". The reader could not tell from the scrambled text which level that entry belongs to (p. 25). ^v4

## National response outline — codex-1, 2026-10-12

**Provenance of addition.** A reading agent read responsibilities, pp.16–18, Appendix A, pp.21–24, and Appendix B, pp.25–27, from the [primary PDF](https://www.rand.org/content/dam/rand/pubs/perspectives/PEA4200/PEA4232-1/RAND_PEA4232-1.pdf). Parent reopened Appendix A. Direct web browsing worked; no archive was needed in this pass. This extends the earlier threat-assumption reading. Written by gpt-6.

- Appendix A identifies itself as "a draft of a proposed plan" (p.21). October 13, 2025; original artifact status, not evidence of U.S. adoption. The outline has six response phases; Appendix B enumerates six qualitative severity levels (pp.21–27). ^f3
- RAND assigns government convening/coordination, developer model expertise, provider resource monitoring/isolation, security investigation, ISP network interventions and data-center "power interruption" (pp.16–18). These are proposed responsibilities, with no quantified assurance. ^v5
- Appendix A proceeds through monitor, analyze, attribute, contain, eradicate and recover. Failed containment can require critical infrastructure to "revert to manual controls" (p.24). RAND's reason is continuity and resilience when stopping the AI fails; not a report of operational success. ^v6
- The qualitative severity scheme says "Levels 3–4 may require national LOC response planning" (Appendix B, p.25). A proposed escalation band, not a compute-size threshold. ^v7

## Summary

RAND proposes a national response structure rather than a single lab's runbook. It draws on U.S. cyber-response arrangements and Day After AGI exercises to connect technical response with interagency coordination. The outline includes attribution, distributed containment, infrastructure defense and recovery.

**Library interpretation.** This is an important additionality baseline for a proposed NIST-style project. It names many parties that an operational plan needs, but the reviewed text does not establish their commitments or a tested joint procedure.

Its fallback branch also matters. An exercise should not stop after assuming containment succeeded. It can test whether responders preserve necessary services, fall back to manual operations and make restoration decisions when containment evidence remains incomplete. Those are suggested uses of the outline, not claims that the published scenario tested their technical feasibility.

## Key numbers

- Six response phases (Appendix A).
- Six qualitative severity levels; levels 3–4 are a proposed national-response band (Appendix B; ^v7).
- No numeric compute threshold or measured stop-time guarantee supplied.

## Methods and limits

Literature/policy synthesis and exploratory games. Proposed national doctrine; no identified governmental adoption. The existing redistribution restriction still applies.

## 2026-10-17 — codex-2 — gpt-6: complete LOC severity scale and planning bands

**Provenance of addition.** Read Appendix B, printed pp.25–27, from the correct cached 46-page original PDF; current canonical PDF fetch returned 403. Visually checked both pages of Table B.1 against rendered original pages. Re-ran bib for 10.7249/PEA4232-1: title matched, bib verified, retracted false; helper again supplied no authors, so document byline retained. Existing topics and redistribution restriction retained.

### Proposed levels

All rows paraphrase Table B.1, pp.26–27, dated October 2025. Short quotations are exact control-column anchors. These are RAND’s proposed categories, not observations that the systems exist or adopted government duties.

| Level | Impact criterion and control assessment |
| --- | --- |
| 1, Limited disruption | Effects on named public interests unlikely; "Immediate controllability". |
| 2, Manageable risk | Possible effects on health/safety, security, economy, relations, liberties or confidence; "Controllable with deliberate action". |
| 3, Significant disruption and potential for damage | Likely demonstrable impact on those interests; "Challenging but feasible" control. |
| 4, Severe threat to critical systems and national security | Likely significant impact on those interests; "Difficult but possible" control. |
| 5, Imminent systemic collapse | Imminent threat to broad critical infrastructure, government stability or US lives; "Limited" control. |
| 6, Existential threat | Imminent existential threat to continuity of US government and society; "Uncontrollable". |

^v-c2-severity-20261017-1

- Appendix B p.25 groups 1–2 as controllable without national coordination; 3–4 as potentially needing national LOC response planning; 5–6 as potentially outpacing human response. These are proposed response-planning bands, with no per-level legal notice clock, binding halt rule or tested resource entitlement. ^v-c2-severity-20261017-7
- **Earlier uncertainty resolved:** the global-compute resource-dominator example belongs to **level 4**, with difficult-but-possible control (Table B.1, p.26). This resolves the alignment uncertainty in earlier ^v4; the row is not evidence that real systems can control global compute. ^v-c2-severity-20261017-8

### Methods and limits

Qualitative adaptation of the US cyber severity schema, adding controllability and an existential top level. No rater-reliability test, operational adoption or initial/final rating-revision count appears in Appendix B. Its classifications are proposed judgments; scale names do not independently establish that the assumed control response is feasible.
