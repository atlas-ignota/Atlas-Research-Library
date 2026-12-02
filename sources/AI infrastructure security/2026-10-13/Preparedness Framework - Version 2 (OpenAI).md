---
type: source
kind: report
title: "Preparedness Framework, Version 2"
author: ["OpenAI"]
issued: 2025-04-15
publisher: "OpenAI"
link: "https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Internal deployment controls at AI developers","Frontier developer decision powers and external constraints","Steganographic collusion among AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Preparedness Framework, Version 2

**Provenance.** Read relevant threshold tables, research categories and Appendix C in the 22-page primary PDF. A parallel reader checked the same sections. [May 2026's announcement](https://openai.com/index/openai-frontier-governance-framework/) still calls Preparedness foundational; no replacement version was located. See [[Frontier Governance Framework (OpenAI)]].

**Who is behind it.** OpenAI's own prospective governance policy.

## Facts

- **Policy definition:** Replication remains a Research Category, including ability to "resist shutdown"; safeguard undermining includes "colluding with oversight models" (§2.3, p.7). As of April 15, 2025; original policy, not capability findings. ^f1
- **Policy trigger:** Cyber "High" includes scaled operations or vulnerability exploitation; "Critical" includes autonomous novel attacks against hardened systems (§2.2, pp.5–6). High requires misalignment safeguards for large-scale internal deployment; Critical constrains further development pending adequate standards. Same date/status. ^f2
- **Proposed assessment:** Appendix C.2 requests monitor "high recall rate" and expert response "before significant harm occurred" (p.19). Same date; illustrative efficacy criteria, not published outcomes. ^f3

## Views

- **Risk argument:** Cyber capability plus long-range autonomy could defeat lab sandboxing/monitoring and disable other risk controls (p.5). ^v1

## Summary

The document defines decision triggers, evidence artifacts and a human approval chain for risks from frontier capabilities. Its tracked categories cover biological/chemical risks, cybersecurity and AI self-improvement. Other areas, including autonomous replication and long-range autonomy, receive research treatment rather than the same operational thresholds. The April 2025 revision also moved persuasion outside Preparedness and nuclear/radiological capability into research. These are changes in the policy's decision scope, not findings that the excluded risks no longer matter.

For deployment, capability and safeguards reports inform the Safety Advisory Group's judgment about residual risk. SAG recommends to the CEO or a designated decision maker. Leadership appoints SAG members and its chair, makes final deployment decisions and can act without SAG participation. The board and its safety committee receive information and can review or reverse decisions. Proposed framework amendments pass through SAG review and the standard decision process.

External evaluation is conditional on the company's judgment of need and the availability or feasibility of testing. The framework also permits competitor-contingent safeguard adjustment subject to stated constraints and public explanation. These qualifications matter when deciding whether a written policy creates an independent substantive veto.

Appendix C supplies illustrative controls and efficacy criteria, including monitoring, privilege restriction and multi-person infrastructure-change review. It does not certify that those controls were deployed, cannot be changed by senior authorities or succeeded against a captured authorizer.

The framework identifies final decision and appointment powers but leaves revoked-insider-access restoration and private-auditor termination unspecified. Read [[GPT-6 Astra System Card]] and [[Pacing model development in an era of cyber-critical capabilities]] for later model experiments and response claims, keeping those separate from prospective policy.

## Key numbers

One-year SAG terms and at least annual framework review (Appendix B, p.15; ^f6). No measured replication success or monitor-response rate supplied.

## Methods and limits

Threshold definitions are qualitative; replication lacks a dedicated operational threshold here.

## Replication versus self-improvement clocks — codex-1, 2026-10-13

**Provenance.** Reread §2.3, Table 1 and Appendix C.2 in the primary PDF; table text extracted, screenshot call returned no inspectable image payload.

- Critical self-improvement's lagging indicator is generational improvement in one-fifth the 2024 wall-clock time, illustratively "just 4 weeks", "sustainably for several months" (Table 1, p.6). Original prospective definition, April 2025, not an observed escape. ^f4
- ARA and long-range autonomy were classified as research because their threat models were "not yet sufficiently mature" (§2.3, p.7). Original policy rationale, April 2025. ^f5

**Library interpretation.** Neither the four-week R&D example nor the Appendix C.2 aspiration for response before harm sets a post-exfiltration shutdown deadline. Replication has no standalone operational resource threshold in this edition.

## Authority, amendments and discretionary review — codex-1, 2026-10-13

**Provenance.** Root read Appendix B, §§4.2–5.2 and Appendix A in the current primary PDF. This adds governance evidence to the same work, rather than creating another note.

- CEO or designee makes deployment and residual-risk decisions; leadership appoints SAG members/chair for one-year terms and can decide "without the SAG’s participation". Board can "reverse a decision". Amendments follow the standard process after SAG review/recommendation (Appendix B, printed p.15). Original policy, April 15, 2025. ^f6
- Third-party capability review/stress-testing is conditional on the company's judgment and availability/feasibility (§5.2, pp.12–13). Exact condition includes "when available and feasible". Original policy, same date; no private-auditor tenure or dismissal rule is stated here. ^f7
- Competitor-triggered safeguard adjustment requires rigorous confirmation, no meaningful added overall risk, public acknowledgement and stronger safeguards than the competitor (§4.3, p.12). The text says "we could adjust". Original prospective exception, same date; not evidence of its use. ^f8
- Appendix A records moving persuasion outside Preparedness and nuclear/radiological capability to Research Categories; autonomy was divided into self-improvement, long-range autonomy and ARA (pp.14–15; §2.3, p.7). Exact migration label: "now Research Categories". Original documented policy revision, same date; not a finding that these risks disappeared. ^f9

**Library interpretation.** SAG is advisory to leadership; board supervision is a separate check. Appointment, amendment and operational authority are connected, but the document does not show who restores a person's revoked account or can terminate a particular auditor contract. The illustrative multi-person approval/change-management examples in Appendix C are not proof that senior authorizers cannot change them.

## 2026-10-16 — codex-2 — gpt-6 — Cyber catastrophe threshold

**Provenance.** Reread original v2 cyber entry, printed pp.5–6, and severe-harm definition p.1 fn1; [official PDF](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf), April 15, 2025. Company policy, not a grid harm assessment.

### Facts
- Severe harm includes thousands killed/gravely injured or “hundreds of billions of dollars of economic damage” (p.1 fn1; 2025-04-15; original policy definition). ^f-c2-20261016-cyber1
- Cyber High includes end-to-end automation against “reasonably hardened targets” or operational vulnerability discovery/exploitation (p.5; same date; original trigger, not measured harm). ^f-c2-20261016-cyber2

### Views
- Critical covers autonomous zero-day development across many hardened critical systems, or novel end-to-end attacks from a high-level goal. Rationale invokes unilateral actors attacking military/industrial systems or OpenAI infrastructure; capability scarcity provides the catastrophe link (p.6). ^v-c2-20261016-cyber1

### Summary and limits
High concerns scaling existing attacks; Critical concerns autonomous novel operations. Neither supplies an outage magnitude, restoration interval, multi-site coordination requirement or software-independent protection assumption. These are prospective qualitative policy thresholds, not calibrated infrastructure damage estimates. GovAI's $100bn scenario is its own operationalization, not an electrical model in this framework.

Cyber and infrastructure resilience: harm definition and capability trigger must remain separate.

## 2026-10-18 — codex-1 — gpt-6 — Version history and amendment comparisons

**Provenance.** Read the official Beta PDF, the original April 2025 v2 archived PDF, the currently served v2 PDF, Appendix A's change log, and the [April 15 announcement](https://openai.com/index/updating-our-preparedness-framework/). Located the same-label replacement through [[Silent Revision - Zhu 2026]] and its manifest, then fetched the original and current files independently. These are editions of this work, so no second source note was made. Bibliography is from the documents and publisher page; bib: page.

**Who is behind it.** OpenAI defines and grades its own commitments. Its explanation that the changes improve rigor is the developer's assessment, not an independent compliance finding.

### Facts: dated editions

| Edition | Document date and retrieval basis | Other versions / full text |
|---|---|---|
| [Preparedness Framework (Beta)](https://cdn.openai.com/openai-preparedness-framework-beta.pdf) | Cover: December 18, 2023 | Preparedness Framework Beta 2023 - Full text |
| [Version 2, original bytes](https://web.archive.org/web/20250415191354id_/https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf) | Cover: April 15, 2025; April 15 archive capture; 170,525 bytes | Preparedness Framework v2 original April 2025 - Full text |
| [Version 2, currently served bytes](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf) | Same cover date and version; 170,399 bytes; SHA-256 fae6e4cc6f7212a010bb9348fc0cde1fe711b9cad426c6a99db97740ee52729b | Existing full text linked above |

- Original and current v2 both say "Version 2. Last updated: 15th April, 2025" (cover). Direct comparison found punctuation edits and deletion of a duplicated value-alignment sentence in Appendix C.2's lack-of-autonomous-capability bullet; Appendix A is unchanged. The later file is not evidence of a substantive v3. The corpus dates its changed bytes between June 7 and June 11, 2025; that interval is the corpus's archive analysis, not a fresh complete CDX audit here. As of October 18, 2026; original files plus explicitly attributed archive dating. ^f-c1-20261018-pf1
- **Governance, weaker external-evaluation requirement:** Beta p.25 says evaluations/mitigations "will be audited by qualified, independent third-parties"; v2 §5.2 pp.12–13 instead conditions independent capability evaluation on "If we deem" deeper testing warranted and "when available and feasible". Safeguard stress-testing similarly depends on company judgment and available high-quality testing. This is a replacement of a standing audit promise with conditional evaluation routes. Appendix C.3 still separately requires independent security audits: deletion of the broader evaluation audit does not erase that security provision. Original policy comparison, December 2023 → April 2025. ^f-c1-20261018-pf2
- **Governance, relaxed drill commitment:** Beta p.25 calls for drills at a "recommended minimum yearly basis"; v2 Appendix A item 10 says "Deprioritize safety drills", preferring continuous red-teaming and safeguard assessment. The latter is a stated substitution, not evidence that a drill happened. Original comparison, same dates. ^f-c1-20261018-pf3
- **Threshold scope and required safeguard changed together:** Beta p.21 permits only post-mitigation "medium" or below for deployment and "high" or below for further development. V2 §2.2/§4 instead retains High/Critical capability triggers, then separately judges sufficient minimization of severe-harm risk. Appendix A item 9 explicitly replaces rerunning capability evaluations on mitigated models with safeguard-efficacy assessment. Removing Low/Medium labels alone therefore does not show safeguards vanished. Original comparison, same dates. ^f-c1-20261018-pf4
- **Threshold scope narrowed/reorganized:** Beta tracked cybersecurity, CBRN, persuasion and model autonomy. V2 Appendix A items 4–5 moves persuasion outside this framework and nuclear/radiological capability into research; autonomy splits into tracked AI self-improvement and research on long-range autonomy/replication. Research work is promised, but does not inherit the tracked-category deployment gate. Original policy comparison, same dates. ^f-c1-20261018-pf5
- **Required safeguard exception added:** v2 §4.3 permits adjusting safeguards after another developer releases High/Critical capability with weaker safeguards, subject to rigorous confirmation, no meaningful increase in overall severe-harm risk, public acknowledgement and more protective safeguards than that peer. Appendix A item 11 discloses it. This qualifies safeguard requirements rather than raising a capability threshold. Original amendment, April 2025. ^f-c1-20261018-pf6
- **Governance/assurance additions:** v2 Appendix A items 7–9 adds risk-specific safeguard guidelines, separate Capabilities/Safeguards Reports and efficacy assessment. The same decision hierarchy continues: Beta p.24 already allowed leadership decisions without SAG participation; that power was not invented in v2. Original comparison, December 2023 → April 2025. ^f-c1-20261018-pf7

### Views

- OpenAI presents the update as clearer, more actionable and rigorous; AI Lab Watch and SaferAI instead emphasize deleted audit/drill/unknown-risk provisions. The old/new policy text establishes the changes; neither explanation demonstrates their operational effect. See [[AI Lab Watch - frozen September 2025 scorecard]] and [[SaferAI Frontier Risk Management Tracker - July 2026 snapshot]]. ^v-c1-20261018-pf1

### Summary and limits

V2 replaces a graded post-mitigation-capability model with separate capability and safeguard judgments. It adds explicit assurance artifacts while narrowing tracked scope and making broad external evaluation more discretionary. Its changelog identifies the drill and marginal-risk changes, but does not enumerate the independent-audit deletion. [[Frontier Governance Framework (OpenAI)]] is a May 28, 2026 companion with regulatory scope and its own update process; the publisher explicitly says Preparedness remains foundational. Searches for later numbered PF editions, revision announcements and v3 found none on October 18, 2026. This is a public-record search result, not a guarantee against unpublished changes.

